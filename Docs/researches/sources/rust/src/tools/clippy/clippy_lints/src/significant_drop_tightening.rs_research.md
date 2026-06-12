# Research: sources/rust/src/tools/clippy/clippy_lints/src/significant_drop_tightening.rs

## Purpose

Implements the nursery `SIGNIFICANT_DROP_TIGHTENING` lint, which tracks values whose type or nested field is marked with `#[clippy::has_significant_drop]` and warns when a significant-drop temporary stays live past its last meaningful use.

## Important APIs/Data Structures

`SignificantDropTightening` owns an `FxIndexMap<HirId, AuxParamsAttr>` for tracked bindings and an `FxHashMap<Ty, bool>` type cache. `AttrChecker` recursively normalizes and searches ADTs, fields, generic arguments, references, raw pointers, slices, and arrays for the significant-drop attribute. `StmtsChecker`, `AuxParams`, and `AuxParamsAttr` capture the first binding, last use, block span, method spans, and whether an expensive statement follows.

## Control Flow

`check_fn` resets state, creates a dummy statement for the body expression, visits statements and tail expressions, then emits diagnostics for tracked bindings with more than one reference and an expensive statement after the last use. The visitor updates tracked values when it sees the initial binding or later local-path uses, suppresses cases with explicit `drop`, and records enough spans to suggest merging a temporary with its only use or inserting `drop(name)` after the last use.

## Dependencies

Depends heavily on HIR visitors, type checking, `try_normalize_erasing_regions`, Clippy source snippets, diagnostic helpers, `get_builtin_attr`, and `mem::drop` diagnostic items. It also uses indentation discovery for multi-part suggestions.

## Integration Points

Registered as a `LateLintPass` and intended to work with Clippy's `has_significant_drop` attribute contract. It integrates with rustc type layout and HIR parent traversal rather than MIR liveness, so it runs during late linting over function bodies.

## Risks

False positives are possible because the lint approximates expense at statement level and treats path/literal expressions as cheap. Recursive type inspection must respect recursion limits and cache pessimistically to avoid cycles. Suggestions are `MaybeIncorrect`, especially when ownership, borrows, or side effects make early drop invalid.

## Test/Build Signals

Useful signals are Clippy UI tests around significant-drop guards, explicit `drop`, nested blocks, method-call merge suggestions, generic/field propagation, and recursion-limit behavior. Build failures would likely appear as rustc private API drift in HIR statement kinds, type normalization, or attribute access.
