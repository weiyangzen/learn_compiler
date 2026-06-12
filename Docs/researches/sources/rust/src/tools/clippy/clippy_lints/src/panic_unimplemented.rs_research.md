# Research: sources/rust/src/tools/clippy/clippy_lints/src/panic_unimplemented.rs

## Purpose

Implements restriction lints for `panic!`, `todo!`, `unimplemented!`, `unreachable!`, and direct `panic_any` calls.

## Important APIs/Data Structures

`PanicUnimplemented` stores `allow_panic_in_tests` from `Conf`. The pass declares PANIC, TODO, UNIMPLEMENTED, and UNREACHABLE and implements `check_expr`.

## Control Flow

`check_expr` first checks for a root macro call. Panics are skipped in always-const contexts and, when configured, tests; other recognized macro diagnostic names emit their respective lints. If no macro root is found, the pass also detects `std::panic::panic_any` function calls.

## Dependencies

Depends on configuration, Clippy macro utilities, test/const-context helpers, diagnostic names, HIR calls/paths, and diagnostics.

## Integration Points

Registered as a standalone late pass. It uses global configuration and rustc diagnostic items rather than the operator pass.

## Risks

Macro classification determines coverage. The test allowance only applies to panic/panic_any, not necessarily to `todo!`/`unimplemented!`/`unreachable!`.

## Test/Build Signals

Signals include UI tests for each macro, `panic_any`, tests with configuration toggles, const contexts, and macro expansion roots.
