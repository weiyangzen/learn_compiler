# Research: sources/rust/tests/ui/nll/issue-54779-anon-static-lifetime.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for #54779, checks if the diagnostics are confusing. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `trait` item(s): `DebugWith`, `DebugContext`; 3 `struct` item(s): `DebugCxPair`, `Foo`, `Bar`; 2 `impl` block(s); 5 `fn` item(s): `debug_with`, `fmt_with`, `fmt_with`, `fmt_with`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L32: `//~ ERROR borrowed data escapes outside of method`.
