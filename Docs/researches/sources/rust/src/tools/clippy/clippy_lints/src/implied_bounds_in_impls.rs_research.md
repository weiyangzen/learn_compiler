# Research: sources/rust/src/tools/clippy/clippy_lints/src/implied_bounds_in_impls.rs

## Purpose
This file implements `IMPLIED_BOUNDS_IN_IMPLS`, detecting redundant bounds in return-position `impl Trait` where one trait bound is already implied by another bound's supertrait.

## Important APIs/Data Structures
`ImplTraitBound` stores a bound span, its explicit super-predicates, trait `DefId`, generic arguments, and associated item constraints. Core helpers include `collect_supertrait_bounds`, `find_bound_in_supertraits`, `is_same_generics`, `try_resolve_type`, `check`, and `emit_lint`.

## Control Flow
`check_generics` examines bound predicates whose origin is `ImplTrait`; `check_ty` examines opaque `impl Trait` type bounds directly. For each bound list, the checker collects non-higher-ranked, unmodified trait bounds that have explicit supertraits. It then checks every bound against those supertraits, comparing trait `DefId`s and generic substitutions/defaults. If a bound is implied and its associated type constraints do not conflict with associated items on the implying trait, it emits a multipart suggestion removing the redundant bound and moving omitted associated constraints onto the remaining bound if needed.

## Dependencies
The module depends on HIR generics, opaque types, associated item constraints, rustc super-predicate queries, type lowering, generic parameter defaults, and multipart diagnostic suggestions.

## Integration Points
This standalone late lint runs in both generic-predicate and type hooks so it catches desugared and direct opaque type forms. It reports complexity issues in function signatures and other `impl Trait` positions.

## Risks
The lint is explicitly non-transitive and only handles direct supertraits. Generic substitution and associated constraint movement are complex, and incorrect suggestions could alter associated type requirements. It skips modified/higher-ranked trait bounds.

## Test/Build Signals
Tests should cover direct supertrait redundancy, generic supertraits, default generic parameters, associated type constraints that need moving, constraints that must suppress linting, single-bound no-op cases, higher-ranked bounds, and opaque type versus predicate-origin paths.
