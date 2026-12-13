# Avenue security audit — 2026-12-13

Scope: this repository (`main` @ 1277323 plus `origin/feat/wasm-provider-api`), after the upstream
repo, website and author disappeared. Method: targeted review of everything that runs at build time, a pattern
sweep of all 6,125 tracked files, and a manual read of every hit. **Not** a line-by-line read of ~3,400 Rust files.

## Verdict

**No malware or backdoor found.** Nothing phones home, collects credentials, persists at startup, downloads code,
or hides executables. Several inherited or design-level risks are worth hardening for our own Windows build.

## What already ran on this PC (build + tests) — clean

| Item | Finding |
|---|---|
| Build scripts (`avenue`, `buildinfo`, `lua50-sys`, `av-image`) | Embed the icon with `rc.exe`, read `git` metadata, compile vendored C. No network, no hidden commands. |
| Proc macro `av-derive` | Only reads `CARGO_MANIFEST_DIR` to build an `include!` path. |
| Cargo config | Repo's sets two env vars; no runner/linker/rustflags overrides. |
| Dependencies | 646 crates, all from crates.io with locked checksums. No git deps, patches or private registries. No typosquats seen. |
| Tracked files | No executables, DLLs or scripts (.ps1/.bat). No file with a wrong format for its extension. No embedded Windows programs. One long encoded blob: a sound test fixture with its generator script. |
| Tests | Process launches only in test/dev crates (spawning the game, building fixture mods with cargo). |

## The game at runtime — clean

- **Network:** the engine contacts no server. `avenue4.dev` appears only in two Cargo metadata fields. The only socket code
  is the original's debug console (`crates/net/src/command_generator.rs`, port 25795, localhost only), which
  **nothing ever starts** (only its unit tests).
- **Personal data:** username/computer name are read like the original game (default mayor name, config); never sent.
  Registry: only *reads* The Sims' install key (My Sims import). No credential/browser/SSH/wallet access.
- **Native code from Plugins:** `add_code_plugins` finds `.so` files but `gzcom_add_library` **never loads them** (logs only).
- **WASM mods:** wasmtime with no WASI; nine game-specific host functions, none touching files, network or processes.
- **Native mods:** load only after the player trusts them and their SHA-256 matches the record.

## Risks to harden (ours to fix, none malicious)

1. **Runs an .exe from Plugins — FIXED 2026-12-13** (branch `harden/plugin-exec-and-lua`). `launch_exception_report_uploader`
   (`crates/avenue/src/app/core.rs`) ran any `Exception Report Uploader.exe` found in the user Plugins, install
   Plugins or app folder, on messages 0x0b627ad3 / 0x49a780b2. Removed with its `spawn_wait` helper; the two
   messages are now explicitly ignored. EA's crash-report service is gone, so nothing is lost; mods never used it.
2. **Plugin Lua can run commands — FALSE ALARM, already handled upstream.** The libraries are opened with `io`,
   but every game Lua state is then sandboxed (B0432): `PLUGIN_LUA_SANDBOX` sets `io`, `os`, `debug`, `loadfile`,
   `dofile`, `require` to nil and makes `loadstring` refuse precompiled bytecode. Applied in
   `SCLua::open_sandboxed` (`crates/av-lua/src/lua.rs`), which the game's factory uses
   (`crates/avenue/src/app/services.rs:291`), and in the script server's own fallback (`script_server.rs:258`).
   Tests: `server_state_has_no_io_os_debug_or_require` and others pass (6 total). The only bypass is setting the
   env var `AVENUE_LUA_IO`, a developer switch for the cheat-box test scripts: never set it when playing.
   The audit missed it because it searched for where `io` is *opened*, not where it is removed afterwards.
3. **Very old image libraries.** Vendored zlib 1.1.3, libpng 1.0.5, libjpeg 6a (kept for 1:1 decoding) have
   public memory-safety CVEs and parse image data from plug-ins. One libpng overflow was already patched
   (commit b913009). **Recommend: fuzz or replace with Rust decoders where bit-exact output allows.**
4. **Launcher: don't use it.** Launcher and engine updates are signed (minisign / ed25519, keys compiled in), so a
   re-registered domain can't forge those, but **mod downloads are checked only against a hash from the same
   registry** (`mods.avenue4.dev`); a new domain owner could serve other mods (sandboxed WASM, but still). The
   launcher also depends on `@avenue/ui` from the author's personal GitHub repo, probably gone, so it may not build.
   We run the engine directly, without the launcher.
5. **History is squashed.** All code arrived in one "Initial public release" commit (2026-12-11); only the 69 later
   commits are individually reviewable. They match their messages.

## Not covered

- Vendored C (Lua 5.0, zlib, libpng, libjpeg) not compared byte-for-byte with the upstream tarballs (needs a
  download). Only scanned for dangerous calls.
- Logic-level review of the Rust code (a subtle bug planted in game logic would not show in pattern scans).
- The launcher's ~350 npm packages were checked for sources and install scripts only.
