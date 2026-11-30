# Security Review: Debugger / Network / Asset Surfaces

**Target:** ronjohnsonjr/halcyon-engine (Godot 4.7 beta fork)  
**Scope:** Remote debugger, multiplayer, asset library, GDExtension/plugins, HTTPRequest, JSON-RPC, UPNP, export/signing  
**Date:** 2026-11-30  
**Method:** Source-traced attack paths only; by-design “opened project runs scripts” issues excluded.

---

## VALIDATED FINDINGS

### 0. CRITICAL — `.po` Plural-Forms header → Expression → GDScript RCE

| Field | Value |
| --- | --- |
| **Severity** | Critical |
| **Location** | `core/string/plural_rules.cpp` |
| **Title** | Untrusted translation Plural-Forms evaluated as full Expression (code execution) |

**Description**  
`.po` loaders store the `Plural-Forms` header without gettext-grammar validation (`translation_loader_po.cpp`). On first plural lookup, `PluralRules` parses/evaluates the rule with the general `Expression` engine, which can call any Variant utility — including `bytes_to_var_with_objects()`. Deserializing a crafted `GDScript` object sets `script/source` and runs a static initializer. Publicly disclosed 2026-10-26; still present in this 4.7 beta tree (fix PRs not merged).

**Impact**  
Arbitrary GDScript in the editor or exported game process when a pluralized string is translated after loading a malicious `.po` (AssetLib pack, community translation, project ZIP). Exceeds “data-only translation” trust; chains with Zip Slip / AssetLib installs that drop `.po` files.

**Attack path**
1. Attacker ships `.po` with `Plural-Forms: nplurals=2; plural=bytes_to_var_with_objects(<PackedByteArray of GDScript Variant>);`.
2. Victim installs via AssetLib / project ZIP / loads community translation.
3. Loader stores override (`set_plural_rules_override`).
4. `tr_n` → `PluralRules::parse` → `Expression::parse/execute` → utility `bytes_to_var_with_objects`.
5. GDScript compiles; `_static_init` runs as the process user.

**Evidence**
- `core/io/translation_loader_po.cpp:113-116` / `:229+` — header stored unsanitized  
- `core/string/plural_rules.cpp:40-46` — Expression parse/execute  
- `core/variant/variant_utility.cpp:1107,1770` — `bytes_to_var_with_objects` registered  
- Matches oss-security 2026-10-26 disclosure (unpatched through 4.7.2)

**Remediation**  
Evaluate Plural-Forms with a gettext-only arithmetic subset (no utility/method calls), or deny-list dangerous utilities at this call site (upstream PRs #123130 / #123857).

**Why existing controls fail**  
No grammar allowlist; Expression global scope is intentionally powerful and is reused here for what should be pure data.

---

### 1. CRITICAL — Editor File Server binds all interfaces with empty default password

| Field | Value |
| --- | --- |
| **Severity** | Critical |
| **Location** | `editor/debugger/editor_file_server.cpp` |
| **Title** | Unauthenticated/weak remote filesystem server listens on `0.0.0.0` |

**Description**  
When “Deploy with Remote Filesystem” / file server is enabled, `EditorFileServer::start()` calls `TCPServer::listen(port)` with the default bind address `*` (all interfaces). The password defaults to `""` in editor settings. An empty password matches a client that sends 32 zero bytes (protocol padding), so authentication is effectively disabled by default.

**Impact**  
Any network peer that can reach TCP port 6010 (default) can pull the entire project filesystem (scripts, assets, import remaps, `project.godot`, forced export files). Confidential project IP and embedded secrets in the project tree are exposed. Combined with remote debug of a dumb client, this is the intended deploy path for devices — but defaults make LAN/WAN exposure trivial.

**Attack path**
1. Victim enables Debug → Deploy with Remote Filesystem (persisted in project metadata `debug_options/run_file_server`).
2. Editor calls `server->listen(port)` with no bind address → binds `*` (`core/io/tcp_server.cpp` DEFVAL `"*"`).
3. Password loaded from `filesystem/file_server/password` (default empty).
4. Attacker connects with header `GRFS`, protocol version `1`, and 32 zero password bytes.
5. Server accepts and streams all changed/project files to the attacker.

**Evidence**
- `editor/debugger/editor_file_server.cpp:249-256` — `listen(port)` without bind host; loads password  
- `editor/debugger/editor_file_server.cpp:131-139` — password check  
- `editor/settings/editor_settings.cpp:678-679` — port 6010, password `""`  
- `core/io/tcp_server.cpp:36` — `listen` defaults bind to `"*"`  
- `core/io/remote_filesystem_client.cpp:181-189` — zero-pads password; empty → 32 NUL bytes  

**Remediation**
- Bind to `127.0.0.1` by default; require explicit opt-in for LAN bind.
- Refuse to start if password is empty; generate a strong random password on first enable.
- Prefer TLS or at least challenge-response auth; do not log passwords in verbose mode (`print_verbose` of password at line 138).

**Why existing controls fail**  
Password exists but defaults empty and compares equal to NUL-padded empty client secret. Bind address is never constrained. Feature is opt-in, but once enabled the defaults are unsafe for any shared network.

---

### 2. HIGH — Zip Slip path traversal in asset installer

| Field | Value |
| --- | --- |
| **Severity** | High |
| **Location** | `editor/asset_library/editor_asset_installer.cpp` |
| **Title** | Asset ZIP extraction allows `../` writes outside the project |

**Description**  
`EditorAssetInstaller::_install_asset()` builds `target_path = target_dir_path.path_join(zip_entry)` with no sanitization against `..` segments, absolute paths, or symlink escapes. `FileAccess::open` with `res://../...` resolves via `fix_path` to a filesystem path that still contains `..`, and the OS opens the escaped path. Destination UI may show odd paths, but confirmation does not block traversal.

**Impact**  
A malicious Asset Library package (or local ZIP opened via AssetLib) can overwrite arbitrary files writable by the editor user (SSH keys, shell rc, other projects, editor config under the home directory), not just `res://`. This exceeds “install into project” consent.

**Attack path**
1. Attacker publishes or supplies a ZIP with entry `../../.ssh/authorized_keys` (or similar).
2. User downloads/installs via Asset Library; installer maps entry unchanged (`_update_file_mappings`).
3. On confirm, `_install_asset` computes `res://` + `/` + `../../.ssh/authorized_keys`.
4. `FileAccessUnix::open_internal` → `fix_path` → `$PROJECT/../../.ssh/authorized_keys` → OS resolves outside project.
5. File written; optional follow-on: drop GDExtension/`plugin.cfg` material elsewhere or into the project for later load.

**Evidence**
- `editor/asset_library/editor_asset_installer.cpp:541-564` — unsanitized `path_join` + write  
- `editor/asset_library/editor_asset_installer.cpp:171-190` — mappings copy zip names as-is  
- `core/io/file_access.cpp:254-301` — `fix_path` does not strip `..` after `res://` expansion  
- `core/string/ustring.cpp:5043-5050` — `path_join` does not normalize  

**Remediation**
- After mapping, `simplify_path()` and require final path to remain under `target_dir_path` (reject if not prefix, reject absolute/drive paths, reject `..`).
- Refuse entries with `\\`, NUL, or absolute prefixes before join.

**Why existing controls fail**  
Confirmation dialog lists destinations but does not enforce containment. `DirAccess::ACCESS_RESOURCES` does not sandbox `../` after path fixup. SHA-256 check is skipped when hash is empty (see finding 5) and does not address path names.

---

### 3. HIGH — Zip Slip path traversal in project ZIP install

| Field | Value |
| --- | --- |
| **Severity** | High |
| **Location** | `editor/project_manager/project_dialog.cpp` |
| **Title** | Project-from-ZIP extraction writes escaped paths on the real filesystem |

**Description**  
Project Manager install-from-ZIP uses `DirAccess::ACCESS_FILESYSTEM` and `FileAccess::open(path.path_join(rel_path), WRITE)` where `rel_path` is the zip member path with only the discovered `zip_root` prefix stripped. No check prevents `../` after that prefix.

**Impact**  
Installing a malicious project template/ZIP can write anywhere the user can write, before the project is even trusted as an opened Godot project.

**Attack path**
1. Attacker crafts ZIP with `GoodGame/project.godot` plus `GoodGame/../../evil`.
2. Victim installs via Project Manager (or asset template flow that uses this path).
3. `rel_path` becomes `../../evil`; write goes to filesystem outside chosen install directory.

**Evidence**
- `editor/project_manager/project_dialog.cpp:716-735` — `trim_prefix(zip_root)` then `path.path_join(rel_path)` with no containment check  

**Remediation**  
Same as asset installer: normalize and enforce that resolved path stays under the chosen install directory.

**Why existing controls fail**  
Only `__MACOSX` is filtered; no path containment. Uses raw filesystem access, so escape is immediate.

---

### 4. HIGH — Remote debugger protocol has no authentication; evaluate/live calls are RCE

| Field | Value |
| --- | --- |
| **Severity** | High |
| **Location** | `editor/debugger/editor_debugger_server.cpp` |
| **Title** | Unauthenticated TCP debugger accepts peers and executes expressions / live calls |

**Description**  
`EditorDebuggerServerTCP` listens with zero authentication or TLS. Default bind is `127.0.0.1:6007`, but settings allow any interface address (required for Wi‑Fi device debugging). Any peer that connects is treated as the game (or can speak the editor→game command set if connecting to a `--remote-debug` process). Game-side `RemoteDebugger` handles `evaluate` by parsing an `Expression` with Engine singletons including `OS`, and `scene:live_node_call` / `live_res_call` invoke arbitrary methods.

**Impact**  
- Local attacker (same machine / multi-user): hijack debug session of a running project → `OS.execute`, filesystem APIs, etc.  
- Network attacker when `network/debug/remote_host` is a LAN IP (common Android/iOS workflow): same RCE on the debug game process; with “Keep Debug Server Open”, the editor continues accepting unauthenticated peers.

**Attack path**
1. Editor starts debug server (`EditorDebuggerServerTCP::start`) — no auth handshake in `take_connection()`.
2. Attacker TCP-connects to `remote_host:remote_port` (or steals connection race against the real game).
3. Attacker sends debugger messages. To force break: `break`; then `evaluate` with e.g. `OS.execute("/bin/sh", ["-c", "..."], true)` (OS singleton is injected into expression inputs).
4. Alternatively send `scene:live_node_call` / property writes / `reload_scripts` to alter runtime behavior.

**Evidence**
- `editor/debugger/editor_debugger_server.cpp:81-136` — listen + accept with no auth  
- `editor/settings/editor_settings.cpp:1138-1139` — default host/port  
- `core/debugger/remote_debugger.cpp:549-618` — `evaluate` → `Expression::execute` with singletons  
- `core/debugger/remote_debugger.cpp:722-748` — `break`, reload, breakpoints without auth  
- `scene/debugger/scene_debugger.cpp:365-390` — live node/res call  
- `core/register_core_types.cpp:367` — `OS` registered as Engine singleton  

**Remediation**
- Shared secret or token (editor embeds in `--remote-debug` URI / env; peer must prove it before any commands).
- Default-deny non-loopback binds without explicit “I understand” + mandatory password.
- Restrict `evaluate` / live call surfaces unless a high-privilege flag is set.

**Why existing controls fail**  
Localhost default reduces remote risk but does not authenticate. LAN debugging workflows remove that reduction with no compensating control. Protocol trusts whoever connects first.

---

### 5. HIGH — Debug Adapter Protocol always listens without authentication

| Field | Value |
| --- | --- |
| **Severity** | High |
| **Location** | `editor/debugger/debug_adapter/debug_adapter_server.cpp` |
| **Title** | Unauthenticated DAP on localhost can launch projects and evaluate |

**Description**  
`DebugAdapterServer` auto-starts with the editor (`NOTIFICATION_ENTER_TREE`) on `127.0.0.1:6006` with no token/auth. Clients can `launch` / `attach` and `evaluate`, which forwards to the remote debugger expression evaluator.

**Impact**  
Any local process can drive the editor’s debug/run pipeline and obtain code execution in the context of a launched project (and influence editor debug state) without user interaction beyond having the editor open.

**Attack path**
1. Editor opens → DAP listens on 127.0.0.1:6006.
2. Local attacker sends DAP `initialize` → `launch` (main/current/custom scene) → wait for break → `evaluate`.
3. Expression runs in game via `request_remote_evaluate` → same RCE path as finding 4.

**Evidence**
- `editor/debugger/debug_adapter/debug_adapter_server.cpp:48-49,81-88` — auto-start, bind 127.0.0.1, no auth  
- `editor/debugger/debug_adapter/debug_adapter_parser.cpp:171-246` — launch  
- `editor/debugger/debug_adapter/debug_adapter_parser.cpp:497-516` — evaluate  
- `editor/register_editor_types.cpp:235` — plugin always registered  

**Remediation**  
Require a per-session DAP auth token (VS Code–style `adapterID`/env secret), or bind to a Unix socket with restricted permissions instead of TCP. Do not start until an IDE explicitly requests it.

**Why existing controls fail**  
Localhost bind stops remote WAN attackers only. No authentication among local users/processes.

---

### 6. MEDIUM — Asset Library discards SHA-256 for store releases

| Field | Value |
| --- | --- |
| **Severity** | Medium |
| **Location** | `editor/asset_library/asset_library_editor_plugin.cpp` |
| **Title** | Release downloads never verify integrity hashes |

**Description**  
Release listing always calls `add_release(..., "")` for sha256. Download verification only runs `if (!sha256.is_empty())`, so integrity checks never fire for the current Asset Store API path. TLS protects transport to the configured host, but not swap/compromise of the download origin URL returned by a malicious or compromised repository.

**Impact**  
Weakens supply-chain integrity for AssetLib installs; pairs with Zip Slip (finding 2) to make malicious packages harder to detect automatically.

**Attack path**
1. Attacker controls or MITMs a configured AssetLib repository / CDN URL field.
2. API returns attacker `download_url`; sha256 argument hardcoded empty.
3. ZIP installs without hash failure; Zip Slip or malicious addon payload applies after user confirm.

**Evidence**
- `editor/asset_library/asset_library_editor_plugin.cpp:1955` — sha256 forced `""`  
- `editor/asset_library/asset_library_editor_plugin.cpp:772-779` — verify only if non-empty  

**Remediation**  
Parse and require server-provided hashes; fail closed when missing for HTTPS store assets.

**Why existing controls fail**  
Hash infrastructure exists but is unused for the releases API path.

---

## NEAR-MISSES RULED OUT

| Candidate | Reason ruled out |
| --- | --- |
| **Multiplayer RPC / ENet / WebRTC / WebSocket “missing auth”** | Optional `auth_callback` exists (`scene_multiplayer.cpp`); `RPC_MODE_ANY_PEER` is explicit game design. No engine-level unauthenticated service beyond what games intentionally host. |
| **JSON-RPC module RCE** | Library only (`modules/jsonrpc`); no network bind. Callables are registered by the app. Used by LSP/DAP which are covered separately. |
| **UPNP RCE / unauthenticated engine service** | Script-facing API to talk to routers; no always-on Godot listener. Abuse requires game/editor script calling `add_port_mapping`. |
| **HTTPRequest SSRF / redirect** | Follows redirects by design for games; default `TLSOptions::client()` verifies certs. `client_unsafe` is explicit. Editor AssetLib uses normal client TLS. Not privilege beyond script capability. |
| **GDExtension / plugin auto-load from untrusted project** | Native libs load from `.godot/extension_list.cfg` and plugins from `editor_plugins/enabled` when a project is opened — **by design** once the project is trusted. Asset install does not auto-enable plugins. |
| **Export template Zip Slip** | Uses `simplify_path` and only writes under `contents_dir` prefix / basename; `../` outside contents dir collapses to basename under template dir — not a clean escape. |
| **Android signing auth bypass** | Keystore passwords are user/env supplied; validation helpers exist. No network authentication surface found that bypasses signing. |
| **Editor←game message handlers as editor RCE** | Fake game peer mostly feeds UI (tree, stack, output). No path found from unauthenticated game messages alone to editor `OS.execute` without DAP/evaluate on the game side. |
| **GDScript LSP disk write RCE** | `didChange` updates in-memory parse only; `didSave` reloads from disk. Info disclosure / local unauthenticated LSP remains a softer issue than DAP; not elevated to validated High here. |

---

## Summary

| # | Severity | Title |
| --- | --- | --- |
| 0 | Critical | `.po` Plural-Forms → Expression → GDScript RCE |
| 1 | Critical | File server `*:port` + empty password → full project exfil |
| 2 | High | Asset installer Zip Slip |
| 3 | High | Project ZIP installer Zip Slip |
| 4 | High | Unauthenticated remote debugger → expression/live-call RCE |
| 5 | High | Unauthenticated always-on DAP → launch + evaluate |
| 6 | Medium | AssetLib SHA-256 never applied for releases |

Highest priority remediations: (0) Plural-Forms gettext-only evaluator, (1) file-server bind + mandatory password, (2–3) zip path containment, (4–5) debugger/DAP authentication tokens.

**Note:** Separate known High CVEs in this tree (HDR RLE OOB, binary resource negative string length, OptimizedTranslation OOB) are file-format issues outside the eight requested network/debugger surfaces and are not re-validated here.
