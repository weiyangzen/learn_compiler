# Research: sources/rust/tests/ui/no_std/no-std-no-start-binary.rs

## Purpose
no_std/no_core compiletest coverage. Source comments identify this as: Make sure that we don't emit an error message mentioning internal lang items. It checks compiler behavior when standard runtime assumptions are removed or altered.

## Important APIs/Data Structures
2 `fn` item(s): `handler`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include `#![no_std]`, core library paths.

## Integration Points
Integrated with UI/link/run tests for no_std, no_core, panic strategy, and platform entry-point behavior. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Platform link conventions, panic strategy, and lang item availability affect whether the test is meaningful.

## Test/Build Signals
Compiletest directives: `@ compile-flags: -Cpanic=abort --emit link`. Inline compiletest diagnostics include 1 error. Representative markers: L14: `//~? ERROR using `fn main` requires the standard library`. The test explicitly fixes panic behavior with `-Cpanic=abort`.
