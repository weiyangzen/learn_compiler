# Research: sources/rust/compiler/rustc_borrowck/src/type_check/canonical.rs

## Purpose

`canonical.rs` centralizes execution of canonical/type operations during MIR borrowck type checking. It fully performs trait/type operations, extracts query region constraints, converts them into MIR borrowck region constraints, records universe causes for diagnostics, and provides helpers for predicate proving, normalization, user type ascription, and structural tail computation.

## Important APIs and Data Structures

- `fully_perform_op_raw()` is the standalone operation runner used by type checking and opaque handling.
- `TypeChecker::fully_perform_op()` wraps the raw function with the current checker state.
- `instantiate_canonical()` instantiates canonical values with fresh variables.
- `prove_trait_ref`, `prove_predicates`, `prove_predicate`, and `normalize_and_prove_instantiated_predicates` emit obligations and convert their region constraints.
- `normalize`, `deeply_normalize`, and `normalize_with_category` run type normalization with localized constraint categories.
- `struct_tail`, `ascribe_user_type`, and `ascribe_user_type_skip_wf` implement common type-checking operations.

## Control Flow

`fully_perform_op_raw` records the current universe, runs `TypeOp::fully_perform`, checks in debug builds that no raw inference-region constraints leaked, and converts any returned `QueryRegionConstraints` through `ConstraintConversion`. If new universes were created and error information exists, it stores `UniverseInfo` entries for later diagnostics.

TypeChecker methods route all region-generating operations through this function. Predicate proving and normalization use `param_env.and(...)` type ops. User type ascription either runs the normal `AscribeUserType` op or, for the compatibility path, normalizes only the user type and equates it with MIR type while skipping normal WF checks.

## Dependencies

The file depends on `BorrowckInferCtxt`, `MirTypeckRegionConstraints`, `ConstraintConversion`, `UniversalRegions`, `RegionBoundPairs`, `TypeOp`, `TypeOpOutput`, canonical inference APIs, MIR `Body` and `ConstraintCategory`, `ObligationCause`, `Unnormalized`, and the `ToUniverseInfo` diagnostic conversion trait.

## Integration Points

MIR type checking uses these helpers whenever type operations may produce lifetime constraints. Opaque type handling calls `fully_perform_op_raw` to equate actual and expected hidden types. Free-region relation building and input/output checking rely on the constraints produced here being localized with correct spans and categories.

## Risks

Bypassing `fully_perform_op` for operations that create region constraints would lose location/category information or leave constraints in the wrong inference context. The debug assertion catches leaked constraints only in debug builds. Universe-cause registration is diagnostic-sensitive for higher-ranked errors. `ascribe_user_type_skip_wf` intentionally skips checks for compatibility and must remain narrowly used.

## Test and Build Signals

Signals include successful trait predicate, normalization, user type ascription, HRTB, and opaque hidden-type tests. Debug builds should not hit leftover-region-constraint panics. UI diagnostics should retain precise spans/categories for predicates, annotations, and generated universe errors.
