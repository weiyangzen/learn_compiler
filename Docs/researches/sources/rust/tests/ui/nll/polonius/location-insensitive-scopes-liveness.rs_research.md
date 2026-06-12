# Research: sources/rust/tests/ui/nll/polonius/location-insensitive-scopes-liveness.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This is a non-regression test about differences in scopes computed by NLLs and `-Zpolonius=next` found during the crater run for PR #117593. Live loans were computed too early compared to some of the liveness data coming from later passes than `liveness::trace`, on some specific CFGs shapes: a variable was dead during tracing but its regions were marked live later, and live loans were not recomputed at this point. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `S`; 6 `fn` item(s): `repro1`, `do_it`, `repro2`, `repro3`, `debug_interface`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius_next polonius`; `@ check-pass`; `@ [polonius_next] compile-flags: -Z polonius=next`; `@ [polonius] compile-flags: -Z polonius`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
