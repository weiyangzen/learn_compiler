# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests.rs

## Purpose
This file is the central `hir-ty` test harness. It defines helper functions for fixture-based type inference tests, annotation checking, mismatch checking, inference dumps, module traversal, and a salsa incremental regression test.

## Important APIs/Data Structures
- Test helper entry points: `check_types`, `check_types_source_code`, `check_no_mismatches`, `check`, `check_infer`, and `check_infer_with_mismatches`.
- `check_impl` validates `//^` annotations for types, mismatches, and adjustments.
- `infer`/`infer_with_mismatches` produce sorted textual inference dumps.
- `visit_module` recursively walks module declarations, impl items, trait items, enum variants, and block-local modules.

## Control Flow
Fixture text is loaded into `TestDB`, annotations are extracted, modules are discovered, definitions with bodies are sorted by source position, and `InferenceResult::of` is queried. The harness maps expressions, patterns, and type refs back to syntax ranges, displays inferred types, compares adjustments, and reports unchecked or unexpected annotations. The inference dump path also inspects signature const expressions and field-defined anon consts.

## Dependencies
It depends on `TestDB`, body/source maps, HIR def maps, syntax AST nodes, display traits, inference diagnostics, adjustments, `expect-test`, and fixture utilities.

## Integration Points
All submodules listed at the top use these helpers. The harness is the primary verification surface for type inference, diagnostics, coercions, closures, macros, traits, patterns, and incremental behavior.

## Risks
Annotation matching is range-sensitive and can fail after formatting or parser changes. Synthetic syntax is skipped, which is necessary but can hide missing source mappings. `visit_module` must stay aligned with HIR item kinds or tests may miss new definition categories.

## Test/Build Signals
The `salsa_bug` test mutates fixture text after inference to ensure incremental recomputation remains stable. Snapshot helpers document how to update expect output with `UPDATE_EXPECT=1 cargo test -p hir_ty`.
