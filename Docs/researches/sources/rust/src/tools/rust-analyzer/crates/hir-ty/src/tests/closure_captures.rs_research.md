# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/closure_captures.rs

## Purpose
This test module verifies closure capture analysis: captured places, capture kinds, source spans, projected fields/derefs, and captured types.

## Important APIs/Data Structures
- `display_place` renders a `closure_analysis::Place` from a captured local and its projections.
- `check_closure_captures` loads a fixture, runs inference for body defs, extracts `closures_data`, and compares rendered captures to an `expect`.
- Tests cover `ByRef(Immutable)`, `ByRef(Mutable)`, and `ByValue` captures across many syntax forms.

## Control Flow
The helper builds a `TestDB`, walks module definitions with `visit_module`, runs `InferenceResult::of`, maps each closure and capture source back to text ranges, renders the captured local definitions, capture spans, place path, captured type, and capture kind, sorts results by closure/local range, and checks exact output.

## Dependencies
It depends on `TestDB`, `InferenceResult`, closure analysis `Place`, HIR body/source maps, ADT/field metadata, `TyKind`, display helpers, syntax pointers, and `expect-test`.

## Integration Points
These tests validate interactions among inference, closure capture minimization, place projection normalization, type display, source mapping, ADT field lookup, and erased lifetime display.

## Risks
Expected output is tightly coupled to text ranges and display formatting. `display_place` assumes projection types agree with field projections and uses `never!` for impossible cases. Some tests rely on alias normalization or failed const normalization behavior, so unrelated solver/display changes can affect output.

## Test/Build Signals
The test cases cover deref patterns, mutable borrows, wildcard/non-consuming patterns, field captures, autoref, multiple usages, nested closures, associated-type alias normalization, and graceful behavior when place normalization fails.
