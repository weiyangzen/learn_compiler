# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/assembly/structural_traits.rs

## Purpose

`structural_traits.rs` provides structural decomposition helpers for built-in trait candidates. It computes constituent types for auto traits, sizedness, copy/clone, callable traits, async callable traits, const destruct conditions, and object candidate predicates.

## Important APIs and Data Structures

- `instantiate_constituent_tys_for_auto_trait()` returns component types that must satisfy an auto trait.
- `instantiate_constituent_tys_for_sizedness_trait()` returns the tail or constraint type for `Sized`/`MetaSized`.
- `instantiate_constituent_tys_for_copy_clone_trait()` returns fields/upvars/witnesses relevant to structural `Copy`/`Clone`.
- `extract_tupled_inputs_and_output_from_callable()` extracts `Fn*` input/output types.
- `AsyncCallableRelevantTypes` holds async callable input, output coroutine, and awaited return type.
- `extract_tupled_inputs_and_output_from_async_callable()` handles `AsyncFn*` decomposition and nested helper predicates.
- `extract_fn_def_from_const_callable()` extracts callable identity for const-call conditions.
- `const_conditions_for_destruct()` computes `[const] Destruct` requirements.
- `predicates_for_object_candidate()` builds extra requirements for built-in `dyn Trait` object candidates.

## Control Flow

Structural trait helpers pattern-match on `TyKind`. Primitive and trivially supported types often return an empty binder of constituents. Compound types return fields, tuple elements, closure upvars, coroutine witnesses, opaque hidden types, or sizedness tail constraints. Unsupported or non-structural cases return `NoSolution`; unexpected unresolved type variables and bound types panic.

Callable helpers validate ABI compatibility, target features, closure kind, coroutine-closure capture rules, and async helper requirements. Ambiguous coroutine-closure kinds produce projected upvar types through `AsyncFnKindHelper`. Object candidate predicates elaborate supertrait requirements, add associated type item bounds, and replace projections on `Self` with projection terms from the dyn object's existential bounds when uniquely matching.

## Dependencies

The file depends on `rustc_type_ir` type constructors, lang items, projection lang items, binders, fallible folding, `Unnormalized`, ADT metadata, coroutine/closure argument accessors, and elaboration. It also depends on `EvalCtxt`, `Goal`, `NoSolution`, `AdtDestructorKind`, and `SolverDelegate`.

## Integration Points

`assembly/mod.rs` calls these helpers when constructing built-in candidates for auto traits, `Sized`/`MetaSized`, `Copy`/`Clone`, `Fn*`, `AsyncFn*`, `Future`, iterator/coroutine traits, const destruct, object candidates, and related lang item behavior. The object predicate path feeds nested goals back into candidate evaluation.

## Risks

Each type-kind table must stay synchronized with language semantics and, where comments note it, the old solver. Coroutine and async closure handling depends on closure-kind inference and feature gates. Returning `NoSolution` versus an empty constituent list has different meanings and can change trait satisfaction. Object projection replacement can become ambiguous if multiple existential projection bounds match. Const destruct conditions must account for fields and const `Drop` accurately.

## Test and Build Signals

Signals include tests for auto traits over fields/upvars/witnesses, sizedness tail behavior, copy/clone structural rules, callable and async-callable trait implementations, coroutine clone gating, const call/destruct behavior, object bound candidates with associated type constraints, projection replacement ambiguity, and parity tests with the old solver where comments require synchronization.
