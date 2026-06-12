# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0045_ambiguous_trait_object.rs

## Purpose
Validation fixture for ambiguous `+` in trait object types.

## Important APIs/data structures
Includes reference, pointer, function-return, and cast contexts with `dyn Trait + Bound` forms.

## Control flow
Reference/pointer/function pointer validators delegate to `validate_trait_object_ty_plus`, which detects multiple bounds and rejects contexts where the previous significant token is not `(`, `<`, or `=`.

## Dependencies
Depends on dyn trait type ASTs, bound lists, trivia skipping, and validation tests.

## Integration points
Covers ambiguous trait object validation in `validation.rs`.

## Risks
The code notes this is context-dependent parse behavior modeled as validation, so parser precedence changes can affect output.

## Test/build signals
The fixture must produce errors matching its `.rast`.
