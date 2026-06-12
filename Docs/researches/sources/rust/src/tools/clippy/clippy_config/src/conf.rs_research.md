# Research: sources/rust/src/tools/clippy/clippy_config/src/conf.rs

## Purpose

`conf.rs` defines Clippy's user-facing configuration surface and TOML parsing logic. It generates the `Conf` struct, default values, metadata, custom deserialization diagnostics, config-file discovery, and singleton loading.

## Important APIs and Data Structures

Key items include `Conf`, `get_configuration_metadata`, `sanitize_explanation`, `lookup_conf_file`, `Conf::read`, `TryConf`, `ConfError`, `FieldError`, `Suggestion`, `define_Conf!`, and many default constants. The `define_Conf!` macro declares all config fields, default providers, serde field identifiers, docs, lint associations, deprecation metadata, and metadata export.

## Control Flow

`lookup_conf_file` searches from `CLIPPY_CONF_DIR`, then `CARGO_MANIFEST_DIR`, then `.` upward for `.clippy.toml` or `clippy.toml`. `Conf::read` caches one parsed config in a `OnceLock`, reports discovery warnings/errors through `Session`, loads the source file, deserializes TOML with spans, applies `".."` default-extension behavior, validates ordering group references, reads MSRV from Cargo metadata, and emits nonfatal diagnostics.

## Dependencies

The file depends on `serde`, `toml`, `itertools`, rustc session/source/span/error APIs, `clippy_utils::msrvs::Msrv`, edit distance utilities, and custom config types from `types.rs`.

## Integration Points

Every Clippy lint that reads `Conf` depends on fields generated here. `metadata.rs` and documentation tooling use `get_configuration_metadata`. `clippy_dev fmt` parses this macro region to sort configuration entries, and tests assert that nondeprecated config variables appear in UI TOML coverage.

## Risks

The macro is a single source of truth; mistakes affect parsing, documentation, defaults, and lint behavior simultaneously. Span calculation must match TOML byte offsets for useful diagnostics. The file includes duplicated `extend_vec_if_indicator_present` calls for `disallowed_names`, which is a notable maintenance risk if intentional behavior is not documented.

## Test and Build Signals

Signals include `clippy_config` tests passing, `cargo dev fmt --check` preserving the generated config ordering, no parse diagnostics for valid `clippy.toml`, helpful unknown-field suggestions, and UI TOML tests covering all nondeprecated config fields.
