# Research: sources/rust/tests/ui/macros/panic-temporaries-2018.rs

## Purpose
This UI test covers `panic-temporaries-2018` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Exercises this matcher in panic_2015:; ($fmt:expr, $($arg:tt)+) => $crate::panicking::panic_fmt(...).

## Important APIs/Data Structures
- Built-in or standard macros exercised: `panic`, `unreachable`.
- Function contexts: `f`, `fmt`, `main`, `panic_display`, `panic_fmt`, `panic_str`, `require_send`, `unreachable_display`.
- Named items/types: `Display`, `NotSend`.
- Attributes/directives include `allow(non_fmt_panics, unreachable_code)`.

## Control Flow
- Macro invocations such as `panic`, `unreachable` drive expansion and diagnostic generation.
- The function item(s) `f`, `fmt`, `main`, `panic_display`, `panic_fmt`, ...` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `std::fmt::{self, Display}`, `std::marker::PhantomData`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Name resolution and hygiene regressions may appear only through expanded spans or `$crate` rewriting.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
