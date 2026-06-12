# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/config.rs

## Purpose

`config.rs` parses the simple `config.txt` file used to enable or disable boolean build-system and test-suite switches.

## Important APIs/Data Structures

The module exposes `get_bool(name: &str) -> bool`. Internally `load_config_file()` strips comments, trims whitespace, ignores empty lines, and parses either bare keys or `key=value` entries into `(String, Option<String>)` pairs.

## Control Flow

`get_bool` reloads the file, collects entries matching the requested name, returns false if absent, rejects any boolean entry that carries a value, and returns true otherwise.

## Dependencies

Dependencies are `std::fs`, `std::process`, the working-directory `config.txt`, and callers that know the expected key names.

## Integration Points

It integrates with `main.rs`, `build_sysroot.rs`, and `tests.rs` for `keep_sysroot` and test-suite toggles such as `testsuite.no_sysroot`, `testsuite.base_sysroot`, and individual test names.

## Risks

Risks include reparsing the file on every query, requiring the current directory to be the cg_clif root, silent acceptance of duplicate bare keys, and process exit on valued boolean entries. There is no schema validation for unknown keys.

## Test/Build Signals

Signals are successful `./y.sh test` honoring commented/uncommented `config.txt` entries and failure diagnostics when a boolean key is mistakenly written with `=`.
