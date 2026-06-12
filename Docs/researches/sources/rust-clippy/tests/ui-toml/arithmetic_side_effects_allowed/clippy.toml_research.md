# Research: sources/rust-clippy/tests/ui-toml/arithmetic_side_effects_allowed/clippy.toml

## Purpose
Clippy configuration fixture for arithmetic_side_effects_allowed configuration and arithmetic lint exemptions.

## Important APIs/Data Structures
Important keys: arithmetic-side-effects-allowed, arithmetic-side-effects-allowed-binary, arithmetic-side-effects-allowed-unary. Values here tune lint thresholds, allow lists, MSRV, module style, or metadata requirements depending on the directory.

## Control Flow
The test harness places this file next to the fixture crate/source. Clippy config discovery loads it before lint execution, and lints consult the resulting `Conf` values while producing diagnostics.

## Dependencies
Depends on Clippy configuration parsing, serde/TOML value typing, and the sibling Rust/Cargo fixture.

## Integration Points
Integrated by UI-toml or UI-cargo tests; sometimes paired with an alternate `.clippy.toml` to test multiple-config detection.

## Risks
Risks include key renames, default-value changes, parser diagnostics changing, or the config being ignored because of path/discovery changes.

## Test/Build Signals
Signals come from UI expected diagnostics, especially configuration-error tests for bad TOML or wrong value types.
