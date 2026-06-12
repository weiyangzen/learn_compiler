# Research: sources/rust/tests/ui/macros/format-args-temporaries-async.rs

## Purpose
This UI test covers `format-args-temporaries-async` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Custom macro invocations: `unimplemented`.
- Built-in or standard macros exercised: `write`, `writeln`.
- Function contexts: `async_main`, `main`, `poll`, `write_fmt`.
- Named items/types: `AsyncStdout`, `WriteFmtFuture`.

## Control Flow
- Macro invocations such as `unimplemented`, `write`, `writeln` drive expansion and diagnostic generation.
- The function item(s) `async_main`, `main`, `poll`, `write_fmt` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `std::fmt::{self, Display}`, `std::future::Future`, `std::io`, `std::pin::Pin`, `std::task::{Context, Poll}`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
