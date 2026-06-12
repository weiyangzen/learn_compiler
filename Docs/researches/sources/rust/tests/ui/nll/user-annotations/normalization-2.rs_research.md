# Research: sources/rust/tests/ui/nll/user-annotations/normalization-2.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Make sure we honor region constraints when normalizing type annotations. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
3 `trait` item(s): `Trait`, `TraitAssoc`, `Project`; 1 `struct` item(s): `Struct`; 1 `enum` item(s): `MyTy`; 3 `impl` block(s); 7 `type` item(s): `Assoc`, `Assoc`, `Ty`, `Struct`, `Enum`, `Struct`, `Enum`; 3 `const` item(s): `CONST`, `TRAIT_CONST`, `TRAIT_CONST`; 13 `fn` item(s): `method`, `method2`, `trait_method`, `trait_method`, `test_local`, `test_closure_sig`, `test_path`, `test_call`, `test_variants`, `test_method_call`, `test_struct_path`, `test_pattern`. feature gates: `more_qualified_paths`. Key language surfaces: lifetimes, associated types/constants, closures/coroutines, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `MyTy::*`.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ check-fail`. Inline compiletest diagnostics include 28 error. Representative markers: L44: `//~^ ERROR lifetime may not live long enough`; L49: `//~^ ERROR lifetime may not live long enough`; L51: `//~^ ERROR lifetime may not live long enough`; L56: `//~^ ERROR lifetime may not live long enough`. Additional markers continue through the file.
