# Research: sources/rust/compiler/rustc_builtin_macros/src/test.rs

## Purpose
This file implements expansion of `#[test]`, `#[bench]`, and `#[test_case]`. It validates annotated items, removes them from non-test builds, and in test builds generates libtest-compatible descriptor constants plus access to the `test` crate.

## Important APIs/data structures
Entry points are `expand_test_case`, `expand_test`, `expand_bench`, and `expand_test_or_bench`. Supporting helpers include `not_testable_error`, `get_location_info`, `item_path`, `should_ignore`, `should_ignore_message`, `should_panic`, `test_type`, `check_test_signature`, and `check_bench_signature`. Internal enums `ShouldPanic` and `TestType` model descriptor fields.

## Control flow
`expand_test_case` marks functions, consts, or statics public and adds `rustc_test_marker` when `should_test` is true; otherwise it omits the item. `expand_test` and `expand_bench` validate duplicate/syntax conditions and delegate to `expand_test_or_bench`. That function accepts item or item-statement functions, rejects non-test builds, rejects naked functions, validates signatures, builds a `test::TestDescAndFn` constant with name, ignore, should-panic, source-location, and type metadata, creates a closure invoking the original function through `test::assert_test_result`, and returns extern crate, descriptor const, and original item.

## Dependencies
The module depends on AST construction, attribute parsing for `#[should_panic]`, rustc diagnostics from `crate::errors`, utilities for attribute validation/duplicates, source-map location info, and libtest item names such as `StaticTestFn`, `StaticBenchFn`, `TestDesc`, `ShouldPanic`, and `TestType`.

## Integration points
`lib.rs` registers `test`, `bench`, and `test_case` as legacy attributes. `test_harness.rs` later collects generated `rustc_test_marker` constants to synthesize the test runner. The generated closure uses `#[coverage(off)]` so coverage instrumentation avoids test harness wrappers.

## Risks
Signature validation occurs before type checking, so checks are intentionally syntactic and can be incomplete. Generated identifiers must avoid collisions, especially bench parameter names. Source location and test path construction are user-visible in libtest output. Non-test builds must omit annotated test items correctly without losing diagnostics for invalid attributes where appropriate.

## Test/build signals
UI and run-pass tests for `#[test]`, `#[bench]`, `#[test_case]`, invalid signatures, `#[should_panic]`, ignored tests, source locations, naked function incompatibility, and non-test configuration are the important signals. Crate compilation checks descriptor AST construction against libtest-facing names.
