# Research: sources/rust/tests/ui/nll/trait-associated-constant.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test cases where we put various lifetime constraints on trait associated constants. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
1 `trait` item(s): `Anything`; 3 `struct` item(s): `OKStruct1`, `FailStruct`, `OKStruct2`; 3 `impl` block(s); 4 `const` item(s): `AC`, `AC`, `AC`, `AC`; 1 `fn` item(s): `main`. feature gates: `rustc_attrs`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `std::option::Option`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L22: `//~^ ERROR: const not compatible with trait`.
