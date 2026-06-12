# Research: sources/rust/tests/ui/consts/const-int-pow-rpass.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const int pow rpass`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `wrapping_next_power_of_two`.

## Important APIs/Data Structures
- `const IS_POWER_OF_TWO_A` is declared in `const IS_POWER_OF_TWO_A: bool = 0u32.is_power_of_two();`.
- `const IS_POWER_OF_TWO_B` is declared in `const IS_POWER_OF_TWO_B: bool = 32u32.is_power_of_two();`.
- `const IS_POWER_OF_TWO_C` is declared in `const IS_POWER_OF_TWO_C: bool = 33u32.is_power_of_two();`.
- `const POW` is declared in `const POW: u8 = 3u8.pow(5);`.
- `const CHECKED_POW_OK` is declared in `const CHECKED_POW_OK: Option<u8> = 3u8.checked_pow(5);`.
- `const CHECKED_POW_OVERFLOW` is declared in `const CHECKED_POW_OVERFLOW: Option<u8> = 3u8.checked_pow(6);`.
- `const WRAPPING_POW` is declared in `const WRAPPING_POW: u8 = 3u8.wrapping_pow(6);`.
- `const OVERFLOWING_POW` is declared in `const OVERFLOWING_POW: (u8, bool) = 3u8.overflowing_pow(6);`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 13 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(wrapping_next_power_of_two)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
