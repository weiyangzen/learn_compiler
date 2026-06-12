# Research: sources/rust/tests/ui/nll/issue-30438-b.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Modified regression test for Issue #30438 that exposed an independent issue (see discussion on ticket).

## Important APIs/Data Structures
1 `struct` item(s): `Test`; 1 `impl` block(s); 1 `type` item(s): `Output`; 2 `fn` item(s): `index`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::ops::Index`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L14: `//~^ ERROR: cannot return reference to temporary value`.
