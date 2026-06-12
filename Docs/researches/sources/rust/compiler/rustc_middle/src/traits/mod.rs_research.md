# Research: sources/rust/compiler/rustc_middle/src/traits/mod.rs

## Purpose

`traits/mod.rs` is the central shared data-contract module for rustc trait resolution. It declares submodules and defines obligation causes, selection errors/results, implementation sources, dyn-compatibility violations, and diagnostic helper structures used across type checking, trait solving, borrow checking, and codegen.

## Important APIs/Data Structures

Important types include `ObligationCause`, compact `ObligationCauseCodeHandle`, the large `ObligationCauseCode` diagnostic enum, derived-cause structs, `SelectionError`, `SelectionResult`, `ImplSource`, `ImplSourceUserDefinedData`, `DynCompatibilityViolation`, `DynCompatibilityViolationSolution`, `MethodViolation`, `AssocConstViolation`, and `CodegenObligationError`. `ObligationCause` exposes constructors, `code`, `map_code`, derived-cause builders, and `to_constraint_category`. `ImplSource` exposes nested-obligation accessors and `map`.

## Control Flow

Obligations are created with spans, body IDs, and cause codes. Common `Misc` causes avoid heap allocation; other cause codes are stored behind `Arc`. Derived obligations wrap parent causes, and `peel_derives`, `parent`, and `peel_derives_with_predicate` walk that parent chain for diagnostics. Dyn-compatibility violations format human messages, compute possible fix strategies, collect usable spans, and add suggestions/help to diagnostics.

## Dependencies

The module depends on HIR IDs, spans, diagnostics, small vectors, thin vectors, MIR constraint categories, abstract const errors, type-system objects, associated item metadata, and the sibling `select`, `solve`, `query`, `cache`, and `specialization_graph` modules.

## Integration Points

Typeck and fulfillment use `ObligationCause` to explain why predicates must hold. Selection/evaluation code returns `SelectionResult` and `SelectionError`. Codegen consumes shallow `ImplSource` results. Dyn object checking reports `DynCompatibilityViolation` values and applies `DynCompatibilityViolationSolution` to diagnostics. Region constraints can map selected obligation causes into borrow-checker `ConstraintCategory`.

## Risks

Cause-code size and hashing affect performance because obligations are numerous; this file deliberately skips hashing the full cause code and asserts enum size. Diagnostic parent chains can grow and must remain meaningful. Adding a new cause or dyn-compatibility violation requires updates to message, solution, span, folding/visiting, and any downstream match code.

## Test/Build Signals

Build signals include successful derives for encoding, folding, visiting, stable hashing, and the size assertion on `ObligationCauseCode`. Test signals should include trait error UI tests for derived obligations, where clauses, pattern/type mismatches, dyn incompatibility messages and suggestions, codegen selection failures, const-evaluability failures, and region-category diagnostics.
