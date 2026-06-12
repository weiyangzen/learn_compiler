# Research: sources/rust/src/tools/rustfmt/tests/source/fn-simple.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn simple`, `fn op`, `fn weird_comment`, `fn generic`, `fn foo`, `fn http_fetch_async`, `fn some_func`, `fn zzzzzzzzzzzzzzzzzzzz`, `fn generic_call`, `const JSJitInfo`, `fn`, `fn start_export_thread`, `fn waltz`, `mod foo`, `fn __bindgen_test_layout_i_open0_c_open1_char_a_open2_char_close2_close1_close0_instantiation`, `fn init`, plus 2 more. Rustfmt option markers: `normalize_comments: true`. Fixture metrics: 74 lines, 8 comment/doc lines, 2 macro-call occurrences detected.

## Control Flow
named functions include `simple`, `op`, `weird_comment`, `generic`, `foo`, `http_fetch_async`, `some_func`, `zzzzzzzzzzzzzzzzzzzz`, plus 7 more.

## Dependencies
macro calls: `panic`, `unimplemented`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-simple.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`.
