# Research: sources/rust-clippy/tests/ui-toml/conf_deprecated_key/clippy.toml

## Purpose
Clippy UI-TOML configuration for the `conf_deprecated_key` fixture. It changes lint thresholds, allow-lists, MSRV, or behavior switches consumed by the matching Rust test file.

## Important APIs/Data Structures
The important data structure is the Clippy configuration map represented by TOML assignments. Active keys: `cyclomatic-complexity-threshold`, `blacklisted-names`, and `clippy-feature`. Values: `cyclomatic-complexity-threshold` is set to `2`; `blacklisted-names` is set to `[ "..", "wibble" ]`; `clippy-feature` is set to `"nightly"`.

## Control Flow
There is no executable control flow; the harness loads this TOML before linting the colocated Rust fixture, and each assignment changes the static-analysis path taken by the configured lint.

## Dependencies
Depends on Clippy configuration deserialization and the UI-TOML test harness. The keys must match the configuration schema, including any deprecated aliases intentionally used by the fixture.

## Integration Points
Integrated by path convention: `tests/ui-toml/.../clippy.toml` is discovered alongside Rust tests in the same scenario directory. Active keys are `cyclomatic-complexity-threshold`, `blacklisted-names`, and `clippy-feature`.

## Risks
Schema drift, renamed keys, default-value changes, or TOML type changes can convert an intended positive test into a false negative or can make the harness fail during configuration loading.

## Test/Build Signals
Test signal is configuration parsing plus resulting diagnostic output. `cyclomatic-complexity-threshold` is set to `2`; `blacklisted-names` is set to `[ "..", "wibble" ]`; `clippy-feature` is set to `"nightly"`. Source size is 190 bytes across 7 lines.
