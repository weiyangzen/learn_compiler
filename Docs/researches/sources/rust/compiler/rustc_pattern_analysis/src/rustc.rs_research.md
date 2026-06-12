# Research: sources/rust/compiler/rustc_pattern_analysis/src/rustc.rs

## Purpose

This file adapts the generic pattern-analysis engine to rustc. It lowers rustc THIR patterns and types into generic constructors, implements `PatCx` for rustc context, prints witnesses for diagnostics, emits rustc lints, and exposes `analyze_match` as the rustc-facing entry point.

## Important APIs/Data Structures

- Type aliases re-export rustc-specialized `Constructor`, `ConstructorSet`, `DeconstructedPat`, `MatchArm`, `Usefulness`, `UsefulnessReport`, and `WitnessPat`.
- `RevealedTy<'tcx>` wraps a type after revealing body-local opaque hidden types when allowed.
- `RustcPatCtxt<'p, 'tcx>` stores `TyCtxt`, typeck results, module, typing environment, arena, lint ids/spans, scrutinee validity, refutable mode, and internal state.
- `RustcPatCtxtState` tracks whether a deref pattern was lowered.
- `analyze_match` is the public entry point.

## Control Flow

Pattern lowering begins with `lower_pat`, which maps THIR pattern kinds to generic constructors: bindings and guards unwrap to subpatterns; wild/missing become wildcard; deref patterns become `Ref` or `DerefPattern`; leaf/variant patterns become struct, union-field, or variant constructors; literals and ranges become bool/int/float/string constructors or opaque constants; slices become `Slice`; or-patterns become `Or`.

Type reasoning flows through `ctors_for_ty`, which classifies rustc types into `ConstructorSet` families, including enum variant visibility/emptiness, non-exhaustive enums, slices/arrays, integer ranges, unlistable types, and no-constructor types. `ctor_sub_tys` and `ctor_arity` provide field structure. `analyze_match` reveals the scrutinee type, calls `compute_match_usefulness`, then runs the non-exhaustive omitted variants lint for exhaustive refutable matches.

## Dependencies

The file depends on rustc internals including `rustc_abi`, `rustc_arena`, `rustc_hir`, `rustc_middle`, `rustc_session`, `rustc_span`, and `rustc_index`. It depends on crate modules `constructor`, `lints`, `pat_column`, `rustc::print`, `usefulness`, and `errors`.

## Integration Points

Rustc match checking should call `lower_pat` before creating `MatchArm` values and then call `analyze_match`. The generic algorithm calls back into this context via the `PatCx` implementation for arity, fields, constructor sets, complexity errors, range lints, deref-pattern validation, and variant debug names. Diagnostics use `print_witness_pat`, `print_pat_range`, and helper functions in `rustc/print.rs`.

## Risks

Opaque type revealing must remain consistent between pattern and scrutinee types. Inhabitedness depends on module visibility and hidden type knowledge, so wrong module or typing environment can alter exhaustiveness. Ptr-sized integer ranges use fictitious infinities and need careful diagnostic hoisting. Deref patterns currently cannot mix with normal constructors on the same place; `has_lowered_deref_pat` avoids unnecessary validation but must be set reliably. `lower_pat` assumes upstream THIR pattern lowering has already expanded structurally matchable constants.

## Test/Build Signals

Signals include rustc UI tests for pattern usefulness, constants in patterns, non-exhaustive enums, half-open ranges, overlapping/non-contiguous endpoints, opaque types, never/empty patterns, unions, slices, and deref patterns. Compilation under the rustc feature validates integration with current rustc type and THIR APIs.
