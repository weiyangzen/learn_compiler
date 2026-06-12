# Research: sources/rust/library/test/src/types.rs

## Purpose
Defines the core descriptors, names, function wrappers, runnable adapters, and test-list metadata used by libtest.

## Important APIs/data structures
Key types are `TestType`, `NamePadding`, `TestName`, `TestFn`, `Runnable`, `RunnableTest`, `RunnableBench`, `TestId`, `TestDesc`, `TestDescAndFn`, `TestListOrder`, and `TestList`.

## Control flow
`TestFn::into_runnable` converts generated test functions into executable wrappers. `RunnableTest::run` invokes tests through the backtrace-shortening frame and can run benchmarks once as tests. `RunnableBench::run` delegates to `bench::benchmark`. `TestDesc` computes padded names and display modes.

## Dependencies
Depends on `Bencher`, `CompletedTest`, `__rust_begin_short_backtrace`, and `options`.

## Integration points
Rustc-generated test harnesses create these descriptors; `lib.rs`, `console.rs`, formatters, and result code consume them.

## Risks
Static harness paths intentionally panic on dynamic tests. `TestListOrder::Sorted` must be truthful because exact filtering uses binary search.

## Test/build signals
`src/tests.rs` exercises descriptor filtering, benchmark conversion, padding-related output, and exact sorted filtering.
