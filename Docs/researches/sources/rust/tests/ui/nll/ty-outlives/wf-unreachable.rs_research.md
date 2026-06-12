# Research: sources/rust/tests/ui/nll/ty-outlives/wf-unreachable.rs

## Purpose
NLL type-outlives and well-formedness UI test. Source comments identify this as: Test that we check that user type annotations are well-formed, even in dead code. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `X`; 1 `struct` item(s): `C`; 2 `impl` block(s); 9 `fn` item(s): `uninit`, `var_type`, `uninit_infer`, `infer`, `uninit_no_var`, `no_var`, `infer_no_var`, `required_substs`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 8 error. Representative markers: L6: `//~ ERROR lifetime may not live long enough`; L11: `//~ ERROR lifetime may not live long enough`; L15: `//~ ERROR lifetime may not live long enough`; L21: `//~ ERROR lifetime may not live long enough`. Additional markers continue through the file.
