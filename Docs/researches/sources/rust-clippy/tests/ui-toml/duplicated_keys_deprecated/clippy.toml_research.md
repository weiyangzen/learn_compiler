# Research: sources/rust-clippy/tests/ui-toml/duplicated_keys_deprecated/clippy.toml

## Purpose
Clippy UI-TOML configuration for the `duplicated_keys_deprecated` fixture. It changes lint thresholds, allow-lists, MSRV, or behavior switches consumed by the matching Rust test file.

## Important APIs/Data Structures
The important data structure is the Clippy configuration map represented by TOML assignments. Active keys: `cognitive-complexity-threshold`, and `cyclomatic-complexity-threshold`. Values: `cognitive-complexity-threshold` is set to `2`; `cyclomatic-complexity-threshold` is set to `3`.

## Control Flow
There is no executable control flow; the harness loads this TOML before linting the colocated Rust fixture, and each assignment changes the static-analysis path taken by the configured lint.

## Dependencies
Depends on Clippy configuration deserialization and the UI-TOML test harness. The keys must match the configuration schema, including any deprecated aliases intentionally used by the fixture.

## Integration Points
Integrated by path convention: `tests/ui-toml/.../clippy.toml` is discovered alongside Rust tests in the same scenario directory. Active keys are `cognitive-complexity-threshold`, and `cyclomatic-complexity-threshold`.

## Risks
Schema drift, renamed keys, default-value changes, or TOML type changes can convert an intended positive test into a false negative or can make the harness fail during configuration loading.

## Test/Build Signals
Test signal is configuration parsing plus resulting diagnostic output. `cognitive-complexity-threshold` is set to `2`; `cyclomatic-complexity-threshold` is set to `3`. Source size is 118 bytes across 3 lines.
