# Research: sources/rust/tests/ui/nll/issue-57642-higher-ranked-subtype.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for issue #57642 Tests that we reject a bad higher-ranked subtype

## Important APIs/Data Structures
2 `trait` item(s): `X`, `Y`; 2 `impl` block(s); 4 `type` item(s): `G`, `G`, `F`, `F`; 7 `fn` item(s): `make_g`, `make_g`, `make_f`, `make_f`, `higher_ranked_region_has_lost_its_binder`, `magical`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L32: `//~^ ERROR no associated function or constant named `make_g` found for fn pointer `for<'a>`; L37: `//~^ ERROR no associated function or constant named `make_f` found for fn pointer `for<'a>`.
