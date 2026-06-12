# Research: sources/rust-clippy/clippy_lints/src/panic_unimplemented.rs

## Purpose
Restricts use of `panic!`, `panic_any`, `todo!`, `unimplemented!`, and `unreachable!` in production code.

## Important APIs/Data Structures
Defines `PANIC`, `TODO`, `UNIMPLEMENTED`, and `UNREACHABLE`. `PanicUnimplemented` stores `allow_panic_in_tests` from configuration.

## Control Flow
`check_expr` first detects root macro calls, classifies them by diagnostic name or panic utility, applies const/test exemptions for panic only, and emits the corresponding lint. It separately detects direct `panic_any` calls.

## Dependencies
Uses `Conf`, macro utilities, `is_in_test`, `is_inside_always_const_context`, HIR path resolution, diagnostic items, and `span_lint`.

## Integration Points
Standalone late lint pass registered with all four lint IDs.

## Risks
Configuration only exempts panic in tests, not necessarily `todo` or `unimplemented`. Path-based `panic_any` detection depends on diagnostic item resolution.

## Test/Build Signals
Tests should cover every macro, `panic_any`, const context suppression, configured test suppression, non-test reporting, and macro span reporting.
