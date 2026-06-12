# Research: sources/rust/src/tools/clippy/tests/ui/manual_async_fn.rs

## Purpose
This fixture tests Clippy recognition of `manual_async_fn` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_async_fn`, `clippy::needless_pub_self`. Functions include `fut`, `fut2`, `fut3`, `empty_fut`, `empty_fut2`, `empty_fut3`, `core_fut`, `has_other_stmts`, plus 16 more. Types include structs `S`, `A`, enums none, and traits none. Macros defined here: `issue_12407`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 2); macro invocations and macro-generated spans (2 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::future::Future`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
181 source lines; lint attributes mention `clippy::manual_async_fn`, `clippy::needless_pub_self`; no special compiletest directive beyond inline lint attributes.
