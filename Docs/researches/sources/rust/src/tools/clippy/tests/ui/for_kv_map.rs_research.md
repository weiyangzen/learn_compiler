# Research: sources/rust/src/tools/clippy/tests/ui/for_kv_map.rs

## Purpose
This Clippy UI test fixture exercises map iteration where only keys or only values are consumed. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Here the `*` is not actually necessary, but the test tests that we don't; suggest; `in *m.values()` as we used to.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::for_kv_map`, `clippy::used_underscore_binding`.
- Imports/modules used by the fixture: `use std::collections::*;`, `use std::rc::Rc;`, `use std::collections::HashMap;`.
- Callable entry points and helpers include `main`, `wrongly_unmangled_macros`, `issue16822`.
- Notable macro calls include `println`, `macro_rules`, `test_map`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::collections::*`, `std::rc::Rc`, `std::collections::HashMap`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (11 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.

## Test/Build Signals
- Source size: 110 lines, 87 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::for_kv_map`, `clippy::used_underscore_binding`.
- Inline annotations provide 11 local diagnostic expectations for stderr comparison.
