# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/drop.rs

## Purpose
`drop.rs` computes drop-related facts for types. It finds explicit `Drop` impls for ADTs and determines whether a type definitely has drop glue, may depend on type parameters for drop glue, or has none.

## Important APIs/Data Structures
- `destructor(db, adt)` is a tracked query returning the first matching `Drop` impl for an ADT.
- `DropGlue` has ordered variants `None`, `DependOnParams`, and `HasDropGlue`; ordering lets recursive field checks take the maximum result.
- `has_drop_glue(infcx, ty, env)` is the public recursive entrypoint.
- `has_drop_glue_impl` normalizes the type, tracks visited types to avoid recursion loops, and inspects type structure.

## Control Flow
`destructor` finds the ADT's module, builds a database interner for its crate, looks up the `Drop` lang item, retrieves trait impls for the containing block or crate, and returns the first impl matching `Drop` for the simplified ADT self type.

`has_drop_glue` delegates to `has_drop_glue_impl` with an empty visited set. The implementation structurally normalizes the type, stops on recursive revisits, and then switches on `TyKind`. ADTs with explicit destructors immediately have drop glue. Structs recurse through instantiated fields unless marked `ManuallyDrop` or `PhantomData`; enums take the maximum over variant fields; unions have no field drop glue. Tuples, arrays, slices, closures, coroutines, and coroutine closures recurse into contained element or upvar types. Alias and param types use copy checks to distinguish no drop glue from definite or parameter-dependent glue.

## Dependencies
- `hir_def` supplies ADT IDs, impl IDs, struct flags, and struct signatures.
- `TraitImpls` and `SimplifiedType` provide lookup for `Drop` implementations.
- `InferCtxt`, `ObligationCtxt`, and `ParamEnv` support normalization and copy checks.
- `consteval::try_const_usize` is used to treat zero-length arrays as having no drop glue.
- `rustc_type_ir` type-kind APIs expose ADT, tuple, array, closure, coroutine, alias, and param structure.

## Integration Points
- The type interner's ADT destructor hook maps back to `destructor`.
- MIR or const-eval code can call `has_drop_glue` to decide whether drop operations need to be modeled.
- Struct flags for `ManuallyDrop` and `PhantomData` integrate signature metadata with type-level drop behavior.

## Risks
- Returning the first matching `Drop` impl assumes trait impl lookup ordering is already appropriate.
- Recursive types are treated as no additional drop glue on revisit to break cycles.
- Alias and parameter behavior depends on `type_is_copy_modulo_regions`; incorrect copy results affect drop classification.
- Coroutine witness, pattern, and unsafe binder types are not fully handled.
- Zero-length array detection depends on const evaluation of the length.

## Test/Build Signals
- Build success checks compatibility with trait impl lookup, next-solver type APIs, and struct signature flags.
- Tests should cover explicit `Drop`, nested struct and enum fields, unions, `ManuallyDrop`, `PhantomData`, tuples, arrays including length zero, slices, closures/coroutines with captured values, type params with and without `Copy`, and recursive types.
