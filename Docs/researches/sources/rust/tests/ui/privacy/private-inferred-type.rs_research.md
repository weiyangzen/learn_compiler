# Research: sources/rust/tests/ui/privacy/private-inferred-type.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `priv_fn; //ERROR type `fn() {priv_fn}` is private`, `PrivEnum::Variant; //ERROR type `PrivEnum` is private`, `<u8 as PrivTrait>::method; //ERROR type `fn() {<u8...`. The file has 133 line(s) and 4988 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `priv_fn`, `static_method`, `static_method_generic_self`, `priv_method`, `method_with_substs`, `method_with_priv_params`, `leak_anon1`, `leak_anon2`, `leak_anon3`, `leak_dyn1`, `leak_dyn2`, `leak_dyn3`, `deref`, `method_s3`, `main`
- structs: `PrivTupleStruct`, `PubTupleStruct`, `Priv`, `Pub`, `S1`, `S2`, `S3`
- enums: `PrivEnum`, `PubEnum`
- traits: `PrivTrait`, `PubTrait`, `Trait`, `TraitWithTyParam`, `TraitWithTyParam2`, `TraitWithAssocTy`, `TraitWithAssocConst`
- modules: `m`, `adjust`
- crate attributes: `feature(decl_macro)`, `allow(private_interfaces)`
- item attributes: `derive(Clone, Copy)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std::ops::Deref`, `m::TraitWithTyParam2`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `priv_fn; //ERROR type `fn() {priv_fn}` is private`; `PrivEnum::Variant; //ERROR type `PrivEnum` is private`; `<u8 as PrivTrait>::method; //ERROR type `fn() {<u8 as PrivTrait>::method}` is private`; `ERROR type `fn(u8) -> PrivTupleStruct {PrivTupleStruct}` is private`; `ERROR type `fn(u8) -> PubTupleStruct {PubTupleStruct}` is private`; `ERROR type `for<'a> fn(&'a Pub<u8>) {Pub::<u8>::priv_method}` is private`; ... .
