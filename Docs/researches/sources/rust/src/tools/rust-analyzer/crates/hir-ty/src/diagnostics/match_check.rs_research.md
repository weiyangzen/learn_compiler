# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/match_check.rs

## Purpose
`match_check.rs` lowers rust-analyzer HIR patterns into a simpler typed pattern representation suitable for match usefulness and exhaustiveness checking. It also implements display formatting for those lowered patterns.

## Important APIs/Data Structures
- `PatternError` records lowering problems such as unimplemented patterns, unexpected types, unresolved variants, missing fields, and extra fields.
- `FieldPat` pairs a `LocalFieldId` with a lowered `Pat`.
- `Pat` stores the inferred type and a boxed `PatKind`.
- `PatKind` models wildcards, never patterns, bindings, enum variants, leaves for tuples/structs/single-variant ADTs, deref patterns, bool literals, and or-patterns.
- `PatCtxt` owns the database, inference result, body, and accumulated lowering errors.

## Control Flow
`PatCtxt::lower_pattern` lowers the unadjusted HIR pattern first, then folds inference-provided pattern adjustments in reverse as synthetic deref patterns. `lower_pattern_unadjusted` switches on the HIR pattern kind and consults inference for pattern types, binding modes, and resolved variants.

Tuple and tuple-struct patterns use `lower_tuple_subpats`, which accounts for rest patterns through `enumerate_and_adjust`. Record patterns map field names to local field IDs from variant data. Variant or leaf selection depends on whether inference resolved an enum variant or a non-enum ADT constructor.

The `HirDisplay` implementation reconstructs user-facing pattern text, including variant/struct/union names, record syntax with `..`, tuple syntax with inserted wildcards, deref syntax, bool literals, and or-pattern separators.

## Dependencies
- `hir_def` supplies body patterns, paths, variant IDs, field shapes, signatures, and names.
- `InferenceResult` supplies pattern types, adjustments, binding modes, binding types, and variant resolutions.
- `pat_util::EnumerateAndAdjustIterator` maps tuple-rest pattern positions to field positions.
- `display::HirDisplay` and `HirFormatter` support witness and diagnostic formatting.

## Integration Points
- `expr.rs` uses `PatCtxt` before handing patterns to `pat_analysis::MatchCheckCtx`.
- `pat_analysis.rs` consumes `Pat`, `PatKind`, and `FieldPat` to build `rustc_pattern_analysis` deconstructed patterns.
- Displayed lowered patterns are used in missing-match-arm messages.

## Risks
- Many HIR pattern forms are still lowered as wildcard with `PatternError::Unimplemented`, which suppresses or weakens diagnostics.
- Only bool literals are implemented directly as literal constructors.
- Incorrect handling of match ergonomics adjustments would produce misleading exhaustiveness results.
- Tuple rest handling depends on `expected_len - actual_len`; callers must avoid passing impossible lengths.
- Display code infers constructors from types and variant IDs, so error or unresolved types can degrade to wildcard-like output.

## Test/Build Signals
- Build success checks the lowered pattern model remains compatible with `pat_analysis`.
- Exhaustiveness tests should include tuples, tuple structs, records, enum variants, bindings with subpatterns, references, bools, or-patterns, and rest patterns.
- Tests should verify diagnostics are suppressed rather than falsely emitted when lowering records unresolved variants, missing fields, extra fields, or unsupported patterns.
