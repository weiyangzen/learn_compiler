# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/cargo_config_file.rs

## Purpose
This file loads and parses Cargo configuration output, preserves origin comments for config-relative paths, and manages temporary lockfile copies for Cargo invocations.

## Important APIs and Data Structures
- `CargoConfigFile(String)` stores raw `cargo config get --format toml --show-origin` output.
- `CargoConfigFile::load` invokes Cargo with unstable config-get flags and returns parsed raw output when available.
- `CargoConfigFileReader` stores the raw TOML, line end offsets, and parsed `toml::de::DeTable`.
- `get_spanned`, `get`, and `get_origin_root` access nested TOML values and derive the root directory of their originating config file.
- `LockfileCopy` owns a temporary directory containing a copied `Cargo.lock`.
- `LockfileUsage` selects `--lockfile-path` for Rust 1.82 through before 1.95, or `CARGO_RESOLVER_LOCKFILE_PATH` with `-Zlockfile-path` for Rust 1.95 and later.

## Control Flow
`load` builds a Cargo command from the sysroot, adds `-Z unstable-options config get --format toml --show-origin`, adds `-Zscript` for Rust script manifests, and returns the stdout on success. `CargoConfigFileReader::new` parses the TOML and records line ending offsets. `get_origin_root` locates the source line for a spanned value, inspects the trailing `# origin` comment, ignores environment-variable and CLI origins, converts the origin path to an absolute path, and returns two parents up from the config file path.

`make_lockfile_copy` compares the toolchain version against support thresholds, creates a temp directory, copies the manifest-adjacent lockfile if it exists, tolerates missing lockfiles, and returns a guarded temp lockfile path plus selected usage mode.

## Dependencies
The file uses `toml` spanned deserialization, `paths` absolute and UTF-8 paths, `rustc_hash::FxHashMap`, `temp-dir`, `semver`, `toolchain::Tool`, `ManifestPath`, `Sysroot`, and `utf8_stdout`.

## Integration Points
`CargoConfigFile` is used by environment injection and target tuple discovery. Lockfile copies are used by metadata fetching and build-script Cargo commands to avoid mutating user lockfiles while still allowing Cargo to resolve with a temporary lock.

## Risks
Origin parsing relies on Cargo's `--show-origin` output format and line comments. The two-parent calculation assumes standard `.cargo/config.toml` layout. Lockfile support is version-gated by hard-coded thresholds and uses unstable Cargo features. TOML parse failures silently produce no reader, which degrades config-derived behavior.

## Test and Build Signals
`cargo_config_file_reader_works` validates nested lookup, origin-root extraction, arrays, ignored environment/CLI origins, and Unicode path handling. Build signals include successful compilation against current `toml` internals and Cargo command availability for runtime loading.
