# Research: sources/rust-clippy/tests/ui-toml/item_name_repetitions/threshold0/clippy.toml

## Purpose
Clippy UI-TOML configuration for the `threshold0` fixture. It changes lint thresholds, allow-lists, MSRV, or behavior switches consumed by the matching Rust test file.

## Important APIs/Data Structures
The important data structure is the Clippy configuration map represented by TOML assignments. Active keys: `struct-field-name-threshold`, and `enum-variant-name-threshold`. Values: `struct-field-name-threshold` is set to `0`; `enum-variant-name-threshold` is set to `0`.

## Control Flow
There is no executable control flow; the harness loads this TOML before linting the colocated Rust fixture, and each assignment changes the static-analysis path taken by the configured lint.

## Dependencies
Depends on Clippy configuration deserialization and the UI-TOML test harness. The keys must match the configuration schema, including any deprecated aliases intentionally used by the fixture.

## Integration Points
Integrated by path convention: `tests/ui-toml/.../clippy.toml` is discovered alongside Rust tests in the same scenario directory. Active keys are `struct-field-name-threshold`, and `enum-variant-name-threshold`.

## Risks
Schema drift, renamed keys, default-value changes, or TOML type changes can convert an intended positive test into a false negative or can make the harness fail during configuration loading.

## Test/Build Signals
Test signal is configuration parsing plus resulting diagnostic output. `struct-field-name-threshold` is set to `0`; `enum-variant-name-threshold` is set to `0`. Source size is 64 bytes across 2 lines.
