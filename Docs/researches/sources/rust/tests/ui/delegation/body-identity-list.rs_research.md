# Research: sources/rust/tests/ui/delegation/body-identity-list.rs

## Purpose
This check-pass test verifies that a single explicit delegation body can be shared across a list of delegated trait methods.

## Important APIs/Data Structures
`Trait` defines `foo` and `bar`. `S(u8)` implements the trait by `reuse Trait::{foo, bar}` with a shared body using helper `to_import::check`.

## Control Flow
`main()` calls both methods on `S(0)`. Each delegated method executes the shared block and returns a reference to the inner `u8` as needed by default method forwarding.

## Dependencies
It uses `fn_delegation`, `Option::map`, array construction, and a body-local import.

## Integration Points
The file targets list delegation expansion and identity of body ownership across multiple generated methods.

## Risks
The body must remain valid for every listed method. Divergent signatures would change the intended coverage.

## Test/Build Signals
Expected signal is check-pass with no diagnostics.
