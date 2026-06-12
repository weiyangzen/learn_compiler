# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/match_check/pat_analysis.rs

## Purpose
`pat_analysis.rs` adapts rust-analyzer's lowered pattern and type model to the `rustc_pattern_analysis` engine. It computes match usefulness, constructor sets, constructor arities, subfield types, and witness-pattern reconstruction for diagnostics.

## Important APIs/Data Structures
- Type aliases `DeconstructedPat`, `MatchArm`, and `WitnessPat` bind `rustc_pattern_analysis` generic types to `MatchCheckCtx`.
- `Void` is an impossible string-literal type parameter for unsupported constructor variants.
- `EnumVariantContiguousIndex` maps `EnumVariantId` values to dense indices required by `IndexVec`.
- `MatchCheckCtx` stores the current module, database, exhaustive-patterns feature flag, param environment, and inference context.
- The `PatCx` implementation is the core adapter consumed by `compute_match_usefulness`.

## Control Flow
`MatchCheckCtx::new` captures the module context and reads whether the unstable exhaustive-patterns feature is enabled. `compute_match_usefulness` rejects error-containing types, maps known scrutinee validity into `PlaceValidity`, and runs `rustc_pattern_analysis::compute_match_usefulness` with a fixed complexity limit.

`lower_pat` converts `match_check::Pat` values into deconstructed constructors and indexed fields. `hoist_witness_pat` converts witness patterns from the rustc engine back into local `Pat` values for display.

The `PatCx` trait implementation answers constructor arity, subfield types, visible constructors for a type, feature state, and error handling. ADT constructor sets account for empty enums, non-exhaustive foreign ADTs, uninhabited variants, unions, structs, tuples, references, bools, and never types.

## Dependencies
- `rustc_pattern_analysis` provides constructors, constructor sets, usefulness computation, witness patterns, and the `PatCx` trait.
- `hir_def` provides enum variants, field visibility, attributes, module/crate identity, and unstable feature flags.
- `inhabitedness` helpers decide whether types or enum variants are uninhabited in the current module and param environment.
- `InferCtxt` normalizes field types before analysis.
- The sibling `match_check` module supplies lowered `Pat`, `PatKind`, and `FieldPat`.

## Integration Points
- `expr.rs` calls `MatchCheckCtx::compute_match_usefulness` for `match` and `let` diagnostics.
- `match_check.rs` feeds lowered patterns into `MatchCheckCtx::lower_pat`.
- Witnesses are hoisted back into displayable patterns before user-facing missing-arm strings are built.
- Non-exhaustive and visibility semantics integrate with declaration attributes and module identity.

## Risks
- Unsupported constructors such as integer ranges, slices, deref patterns, and string literals are deliberately unimplemented or unlistable in several paths.
- The fixed complexity limit can suppress diagnostics for large or complex pattern matrices.
- Dense enum indices must remain consistent with enum variant ordering.
- Private uninhabited fields affect usefulness differently depending on visibility from the current module.
- `write_variant_name` is a placeholder because the trait callback lacks database context.

## Test/Build Signals
- Build success verifies the adapter still satisfies `rustc_pattern_analysis::PatCx`.
- Exhaustiveness tests should cover bools, references, tuples, structs, unions, empty enums, non-exhaustive foreign enums, uninhabited variants, and private uninhabited fields.
- Tests should include complexity-limit behavior and feature-gated exhaustive-pattern differences.
