# Research: sources/rust/compiler/rustc_pattern_analysis/src/checks.rs

## Purpose
This file contains pre-usefulness validation checks for match analysis. Its current check rejects matching the same place with both deref-pattern constructors and ordinary constructors, a combination the constructor coverage logic cannot compare.

## Important APIs/data structures
`detect_mixed_deref_pat_ctors` is the public crate-internal entry point. It accepts a pattern context `Cx: PatCx` and a slice of `MatchArm`s, builds a `PatternColumn`, and delegates to `detect_mixed_deref_pat_ctors_inner`. The inner function uses `Constructor` variants such as `Wildcard`, `Opaque`, and `DerefPattern`.

## Control flow
The entry point creates the first pattern column from all arms. The recursive function exits for empty columns, scans the column head patterns, and records whether any deref pattern and any normal constructor appear. Wildcards and opaque patterns are compatible with deref patterns and are ignored for this conflict. If both categories are found, it returns `cx.report_mixed_deref_pat_ctors(deref_pat, normal_pat)`. Otherwise it analyzes present constructors for the column type, specializes the column for each present constructor, and recursively checks subcolumns.

## Dependencies
The file depends on the crate's constructor model, `PatternColumn`, `MatchArm`, and `PatCx` trait. It relies on `PatternColumn::analyze_ctors`, `specialize`, `head_ty`, `iter`, and context-specific error reporting.

## Integration points
This validation should run before usefulness or exhaustiveness analysis so later `Constructor::is_covered_by` logic never receives unsupported deref-versus-normal comparisons. The error type is supplied by the embedding context through `PatCx::Error`.

## Risks
The check is recursive over specialized columns, so constructor analysis and specialization must remain consistent with the main usefulness algorithm. New constructor kinds must be classified carefully: any constructor that cannot compare with `DerefPattern` should remain in the "normal" branch. Overly broad rejection could reject valid wildcard/opaque combinations; under-rejection could panic or misanalyze matches later.

## Test/build signals
Tests should cover direct mixed deref/normal patterns, mixtures with wildcards and opaque patterns, nested fields after specialization, and successful non-mixed cases. Build signals are generic compilation for all `PatCx` implementations and stable error propagation through `Cx::Error`.
