# Research: sources/rust/compiler/rustc_infer/src/infer/relate/generalize.rs

## Purpose
This file implements generalization when an inference variable is instantiated from another type or const. Generalization performs the occurs check, adjusts regions and inference variables for variance and universe visibility, and handles aliases without eagerly creating cyclic inference values.

## Important APIs/Data Structures
`InferCtxt::instantiate_ty_var` and `instantiate_const_var` are the entry points used by type relations. Internally they call `instantiate_var`, `generalize`, and `union_var_term`. `TermVid` abstracts over type and const inference variables. `Generalizer` is a `TypeRelation` implementation that relates a term to itself while replacing unnameable or variance-sensitive components. `MaxUniverse` scans placeholders inside aliases. `Generalization<T>` wraps the generated term, which may itself be an inference variable for delayed alias cases.

## Control Flow
Instantiation first generalizes the source term relative to the target variable's root and universe. If successful, the target variable is unioned with the generalized term. The generalized term is then related back to the source term to emit the necessary subtype, equality, region, alias, or projection obligations. `Generalizer::tys`, `regions`, and `consts` recursively walk the source term, rejecting cycles, replacing unnameable placeholders with errors, and creating fresh variables when variance requires it. Alias terms are either structurally related or replaced by fresh inference variables so normalization can make progress later.

## Dependencies
The file depends on `rustc_middle::ty` relation traits, alias relation directions, `TypeError`, visitor/folder infrastructure, and inference storage for type and const variables. It uses `PredicateEmittingRelation` to register predicates and goals and `StructurallyRelateAliases` to decide alias treatment.

## Integration Points
`TypeRelating` and `LatticeOp` call the instantiation APIs whenever one side of a relation is an unconstrained type or const variable. The generated obligations feed trait fulfillment, projection normalization, and the next trait solver's `AliasRelate` machinery.

## Risks
Occurs-check logic is subtle around aliases, generic const expressions, and higher universes. Replacing aliases with inference variables can be incomplete if escaping bound variables or later normalization would avoid the apparent cycle. Universe lowering inside aliases is intentionally conservative and documented as incomplete for some next-solver cases.

## Test/Build Signals
The comments point to `tests/ui/const-generics/occurs-check/` as important coverage. Additional signals include associated type cycle tests, generic const expression tests, next-trait-solver suites, and compiler bootstrap of `rustc_infer`.
