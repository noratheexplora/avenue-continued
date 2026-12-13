# Avenue (continued)

A native Rust + wgpu reimplementation of SimCity 4 Deluxe that runs on the player's own copy of the game and keeps
saves compatible. This repository continues the GPL-3.0 project originally published at github.com/avenue-4/avenue.

**Status (2026-12-13):** the original repository, website (avenue4.dev) and mod registry (mods.avenue4.dev) are
offline, and it is unknown whether the author returns. This repo is the maintained copy. Primary goal: **a working
Windows build**. Secondary: bug fixes, tests, and a framework for our own **plug-ins / mods / assets**.

- History up to `1277323` (v0.0.4) and the branches `feat/wasm-provider-api` (Mod API 1.3, old issue #13 / PR #18),
  `fix/ci-green-5`, `release/linux-appimage` are the original author's. The sibling repos (avenue-cli,
  community-fixes, the official mods) were not preserved.
- The **launcher (`launcher/`) is not used**: its update and mod endpoints are dead domains, and it depends on
  `@avenue/ui` from the author's personal GitHub repo, which is gone. Run the engine directly.
- Licence duties (GPL-3.0 §5): keep `LICENSE` and `THIRD_PARTY_NOTICES.md`; mark changed code with a dated comment;
  if this is ever published, say clearly that it is a modified version. The "Avenue 4" name and logo are not
  covered by the GPL.

## Security

Audited 2026-12-13 after the author vanished: no malware found ([SECURITY-AUDIT.md](SECURITY-AUDIT.md)). The
original's launch of an `.exe` from Plugins is removed. Plug-in Lua is sandboxed (no `io`/`os`/`debug`/bytecode)
unless `AVENUE_LUA_IO` is set: never set it when playing. Still open: the vendored 1999-era image libraries.

## Commands

```sh
cargo run --release                         # the game
cargo run --release -- --vanilla            # mods off
cargo fmt --all --check                     # CI gate 1
cargo test --workspace --all-targets --no-run   # CI build (CI sets RUSTFLAGS=-D warnings)
cargo test --workspace --no-fail-fast       # all tests; game-data tests skip without an install
cargo test -p <crate>                       # one crate
cargo test -p mod_template -p monthly_report    # example mods
AVENUE_BACKGROUND=1 AVENUE_MUTE=1 cargo test --release -p av-test --test scenarios -- --limit 5   # Lua scenarios (need game data, release)
cargo test -p av-e2e --release --test it <name>::   # end-to-end (boots the game, ~1 GB each)
```

- Building needs **Python 3** on PATH (or `PYTHON3`): `stylo`, under `avenue-ui-blitz`, runs Python in its build
  script, and `avenue`, `av-test`, `av-e2e`, `av-qa` all pull it in. The README never said so.
- On Windows, MSVC **14.52** miscompiles Lua 5.0 (old issue #10); 14.41 and 14.44 work. Build from a plain
  terminal, not a VS developer prompt (`.cargo/config.toml` sets `INCLUDE` for freetype's zlib).
- Game data: `AVENUE_GAMEDATA` = the folder with `SimCity_1.dat`. Put machine-specific values in a Cargo config
  *above* the repo (e.g. `../.cargo/config.toml`), never in the repo's own.
- Clippy pedantic reports ~3,500 pre-existing doc warnings; a change must not add any. Compare the warning count
  before and after rather than expecting a clean run. (The docs mention `lints-baseline.tsv`, but the original
  author git-ignored it; it was never in the repository.)

## Test baseline (main @ 1277323, 2026-12-12, GOG install, Windows)

Full `cargo test --workspace --no-fail-fast`: **13,894 passed, 94 failed, 63 ignored**; about 3 h, of which `av-e2e`
alone took 2.7 h, so run e2e tests by name. The original CI had no game data, so the data-driven tests and all of
av-e2e only ever ran on the author's machine.

- **81 failures, one cause, test kit only.** `Dat::Game` in `crates/av-testkit/src/world.rs:91` opens every `*.dat`
  in the install, including GOG's uninstaller `unins000.dat` → "Not a DBPF file" at `world.rs:485`. The game skips
  archives that fail to open (`crates/avenue/src/app/reg.rs:58`). Fix: keep only files with the `DBPF` magic.
- **`tie_order_kensington`** needs `scenarios/evidence/original-tie/kensington-k0.txt`, which never was in the repo.
  Fix: skip when the evidence is missing.
- **Flaky under parallel runs** (pass alone): `av-sim`
  `path_finder::tests_find_path_and_route::commute_trip_hook_watches_without_changing_the_searches`; `avenue`
  `platform::ui_backing_store_skip_tests::a_restore_over_a_skipped_panel_plots_it_again`.
- **Not yet diagnosed (av-e2e, possible real port bugs):** `original_save_records::original_save_written_back_byte_for_byte`
  and `areas_budget::ordinance_toggled_in_the_budget_window` (save diffs vs the original in cSC4Advice /
  cSC4Advisor / cSC4AdvisorUtility / cSC4VehicleManager records); `sim_long_run_city::traffic_town_survives_another_year`;
  `traffic_worker::traffic_worker_survives_bulldoze_and_save_mid_simulation`; `retained_scene_parity`
  (`bulldoze_then_rotate_settled`: 17,646 px differ from the live draw). Logs: `target/av-e2e/logs/<test>.log`.
- Known game bug (old issue #19): Kensington (London) loses power on every building after the first edit.
- `av-test` `fake_runner` prints panics on purpose (it tests the runner's crash handling).

## Code rules (docs/ARCHITECTURE.md)

- **Behaviour is 1:1 with the original**: simulation, constants, RNG draws, order of operations, float rounding, file
  formats, UI layout. Plumbing may be modern. A change of game behaviour belongs in a mod, not the engine. Engine
  fixes are for crashes, memory safety, security, and places where the port differs from the original.
- Determinism: `framework::collections::{HashMap, HashSet}` only; math feeding the sim through `framework::x86_libm`;
  sort/shuffle via `framework::libcxx`. Performance-only paths gated on `!framework::clock::deterministic()`.
- Zero rustc warnings; `rustfmt` edition 2024. No `unwrap()` on data/I/O; `unsafe` only at FFI with `// SAFETY:`;
  no `#[allow]` without a same-line reason. Functions keep the original's names and shape.
- Commit titles state the user-visible result ("Bulldozing no longer crashes the game in the dust effect's force
  curve"); CHANGELOG.md entries are player-facing.

## Testing and QA tools

- `crates/av-qa` (docs/QA.md): an MCP server for agents fixing the game. `cargo build -p av-qa --release`, then
  `claude mcp add av-qa -- <target>/release/av-qa mcp`. Scripts drive a headless game (`game.template("basic")`,
  `runMonths`, `zoneAt`, `checkInvariants`, `saveDiff`); `qa.record(...)` turns a repro into an `av-e2e` test.
  The intended loop: reproduce → look → fix → record.
- `scenarios/` (scenarios/README.md): Lua 5.0 scenarios run by `av-test`; `port_skips.txt` lists cases skipped for
  known bugs, each a candidate fix.
- `crates/av-e2e`: whole-game tests, at most two at once.

## Mods and plug-ins

### Where plug-ins are read from

- The user folder is a **sandbox**, `%APPDATA%\sc4port\Documents\SimCity 4` on Windows. Only `Regions` is copied in
  (once, `seed_sandbox` in `crates/avenue/src/platform.rs`); **Plugins are not**, so plug-ins for Avenue go in
  `%APPDATA%\sc4port\Documents\SimCity 4\Plugins`. The real `Documents\SimCity 4\Plugins` loads only with
  `--real-user-dir` / `AVENUE_REAL_USER_DIR=1`. `AVENUE_DOCUMENTS` or `-UserDir:<path>` override.
- Registration order, `setup_resources` in `crates/avenue/src/app/reg.rs` (later wins): install `*.dat` → language
  folder → `Sku_Data` → install `Plugins` → user `Plugins` → enabled content mods in load order. Inside a folder:
  NTFS-style sorted (upper-cased), files before subfolders, recursive (`crates/avenue/src/res.rs` ~1823). Any
  non-.dat file that is DBPF is loaded. Native code plug-ins (`.so`/DLL) are listed but never loaded.
- Content mods unpack to `%APPDATA%\sc4port\ModSettings\content\<id>\` (`crates/av-mods/src/package.rs`,
  `crates/avenue/src/mod_boot.rs`).

### Formats and parsers

- DBPF read/write + RefPack/QFS: `crates/dbpf-core` (writer in `dbpf_writer.rs`, example in its README). **No CLI to
  list or dump a .dat exists yet**; nearest: `crates/av-scene3d/examples/s3d_viewer` (`--scan`),
  `crates/av-testkit/src/dat.rs`.
- Exemplars `crates/av-lib/src/sc_res_exemplar_factory.rs`; cohorts and cache `crates/av-res/src/{res_exemplar,exemplar_cache}.rs`;
  lot configs `crates/av-city/src/lot_configuration_manager.rs` + `crates/av-networks/src/lot_configuration.rs`;
  S3D models `crates/av-scene3d/src/res_model.rs`; FSH `crates/av-image/src/fsh.rs`.
- `crates/avenue-scan`: the static verifier for `.citymod` packages (rejects non-DBPF `.dat/.sc4*`, executables in
  non-native mods, nested archives). Run it on our own packages before sharing.

### Kinds

- **Classic plug-ins** (`.dat`, `.sc4lot`, `.sc4model`, `.sc4desc`) work as in the original.
- **Content mods**: `<id>.citymod` zip with `mod.toml` (`kind = "content"`) and plugin files.
- **WASM mods**: built against `crates/mod-api` (API line 1.1 on main; `feat/wasm-provider-api` brings 1.3). Start
  from `examples/mods/template`; `monthly_report` shows settings and tests via `avenue_mod_api::testing`. Build with
  `cargo build --release --target wasm32-unknown-unknown` (`rustup target add wasm32-unknown-unknown` first).
  The original packaging CLI (avenue-cli) was not preserved: a `.citymod` is a zip of `mod.toml` + `mod.wasm`.
  Sandboxed: no WASI, only the game's own host functions.
- Mods folder `%APPDATA%\sc4port\Mods`, settings `%APPDATA%\sc4port\ModSettings` (`choices.toml`);
  `AVENUE_MODS` / `AVENUE_MODS_SETTINGS` override. Turn mods on from the in-game **Mods** button.
- Guides: docs/MODDING.md, docs/MODDING-UI-STANDARD.md.
