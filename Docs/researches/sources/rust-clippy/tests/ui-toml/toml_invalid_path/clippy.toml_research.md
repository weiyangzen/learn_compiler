# Research: sources/rust-clippy/tests/ui-toml/toml_invalid_path/clippy.toml

## Purpose
Clippy UI-TOML configuration for the `toml_invalid_path` fixture. It changes lint thresholds, allow-lists, MSRV, or behavior switches consumed by the matching Rust test file.

## Important APIs/Data Structures
The important data structure is the Clippy configuration map represented by TOML assignments. Active keys: `path`, `path`, `path`, `path`, `path`, and `allow-invalid`. Values: `path` is set to `"bool"`; `path` is set to `"std::process::current_exe"`; `path` is set to `""`; `path` is set to `"std::result::Result::Err"`; `path` is set to `"std::current_exe"`; `allow-invalid` is set to `true`.

## Control Flow
There is no executable control flow; the harness loads this TOML before linting the colocated Rust fixture, and each assignment changes the static-analysis path taken by the configured lint.

## Dependencies
Depends on Clippy configuration deserialization and the UI-TOML test harness. The keys must match the configuration schema, including any deprecated aliases intentionally used by the fixture.

## Integration Points
Integrated by path convention: `tests/ui-toml/.../clippy.toml` is discovered alongside Rust tests in the same scenario directory. Active keys are `path`, `path`, `path`, `path`, `path`, and `allow-invalid`.

## Risks
Schema drift, renamed keys, default-value changes, or TOML type changes can convert an intended positive test into a false negative or can make the harness fail during configuration loading.

## Test/Build Signals
Test signal is configuration parsing plus resulting diagnostic output. `path` is set to `"bool"`; `path` is set to `"std::process::current_exe"`; `path` is set to `""`; `path` is set to `"std::result::Result::Err"`; `path` is set to `"std::current_exe"`; `allow-invalid` is set to `true`. Source size is 273 bytes across 17 lines.
