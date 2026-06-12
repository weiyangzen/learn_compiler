# Research: sources/rust/src/tools/clippy/tests/ui/incompatible_msrv.rs

## Purpose
This Clippy UI test fixture exercises lint behavior gated by configured minimum supported Rust version. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Should warn for `sleep` but not for `Duration` (which was added in `1.3.0`).; `.await` desugaring has a call to `IntoFuture::into_future` marked #[stable(since = "1.64.0")],; but its stability is ignored.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::incompatible_msrv`.
- Rust lint/feature attributes also shape compilation: `stable_features`.
- Imports/modules used by the fixture: `use std::cell::Cell;`, `use std::collections::HashMap;`, `use std::collections::hash_map::Entry;`, `use std::future::Future;`, `use std::thread::sleep;`, `use std::time::Duration;`.
- Implementation blocks cover `Future<Output = ()>)`.
- Callable entry points and helpers include `foo`, `bad_type_msrv`, `test`, `issue12273`, `core_special_treatment`, `lang_items`, `issue14212`, `cstr_and_cstring_ok`, `local_msrv_change_suggestion`, `feature_enable_14425`.
- Notable macro calls include `vec`, `assert_eq`, `panic`, `macro_rules`, `my_panic`, `assert`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Async blocks/functions are compiled to expose future-capture behavior to the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::cell::Cell`, `std::collections::HashMap`, `std::collections::hash_map::Entry`, `std::future::Future`, `std::thread::sleep`, `std::time::Duration`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (22 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.
- Future-size or Send diagnostics can depend on capture layout and compiler lowering details.

## Test/Build Signals
- Source size: 188 lines, 160 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::incompatible_msrv`.
- Inline annotations provide 22 local diagnostic expectations for stderr comparison.
