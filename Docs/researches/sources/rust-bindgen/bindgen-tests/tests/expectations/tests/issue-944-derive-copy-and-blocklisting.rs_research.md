# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-944-derive-copy-and-blocklisting.rs

## Purpose
checks `Copy` derivation behavior when a field type is blocklisted.

## Important APIs/Data Structures
blocklisted placeholder `BlocklistMe` and struct `ShouldNotBeCopy`.

## Control Flow
`Default` zero-initializes the struct; trait derives are compile-time behavior.

## Dependencies
depends on generated blocklist placeholder type and standard zeroing default.

## Integration Points
integrates blocklisted types with derive selection for containing structs.

## Risks
risk is deriving `Copy` for a struct containing a non-Copy or intentionally hidden type.

## Test/Build Signals
successful compilation without `Copy` misuse and layout assertions are the signals.
