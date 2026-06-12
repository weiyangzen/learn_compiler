# Research: sources/rust-clippy/clippy_config/src/conf.rs

## Purpose
This file defines Clippy's configuration schema, default values, TOML deserialization, metadata generation, config-file lookup, diagnostics, and tests ensuring config options are covered.

## Important APIs/data structures
The `define_Conf!` macro generates `Conf`, field defaults, serde field identifiers, `ConfVisitor`, and `get_configuration_metadata`. `TryConf` carries parsed config plus value spans, errors, and warnings. `ConfError`, `FieldError`, and `Suggestion` support diagnostics. Public APIs include `sanitize_explanation`, `lookup_conf_file`, `Conf::read`, and generated `Conf` fields.

## Control flow
`lookup_conf_file` searches upward from `CLIPPY_CONF_DIR`, `CARGO_MANIFEST_DIR`, or `.` for `.clippy.toml` or `clippy.toml`. `Conf::read` memoizes config through `OnceLock`, loads the file through rustc's source map, deserializes via `ConfVisitor`, extends selected defaults when `..` appears, validates source-ordering group references, reads MSRV from Cargo, and emits nonfatal diagnostics.

## Dependencies
It depends on custom types from `types.rs`, `ClippyConfiguration`, `Msrv`, rustc session/source-map/diagnostic APIs, serde, toml, itertools, filesystem/env APIs, and edit-distance suggestions.

## Integration points
All Clippy lints read configuration through this crate. The metadata generator feeds documentation and developer tooling. The test scans `../tests` to ensure every non-deprecated option appears in a test TOML.

## Risks
The macro is the single source of truth; mistakes affect parsing, defaults, docs, and lint behavior. Config errors are nonfatal, so users may unknowingly get defaults after diagnostics. Span mapping from TOML ranges must stay correct for useful diagnostics.

## Test/build signals
Signals include `cargo test -p clippy_config`, especially `configs_are_tested`, plus Clippy UI TOML tests and diagnostics for unknown, duplicate, deprecated, or malformed fields.
