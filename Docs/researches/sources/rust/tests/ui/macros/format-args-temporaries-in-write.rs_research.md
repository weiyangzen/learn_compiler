# Research: sources/rust/tests/ui/macros/format-args-temporaries-in-write.rs

## Purpose
This UI test covers `format-args-temporaries-in-write` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Empty but this is a necessary part of the repro. Otherwise borrow; checker is fine with 'a dangling at the time that MutexGuard goes out.

## Important APIs/Data Structures
- Built-in or standard macros exercised: `write`, `writeln`.
- Function contexts: `drop`, `fmt`, `lock`, `main`, `write_fmt`.
- Named items/types: `Mutex`, `MutexGuard`, `Out`.

## Control Flow
- Macro invocations such as `write`, `writeln` drive expansion and diagnostic generation.
- The function item(s) `drop`, `fmt`, `lock`, `main`, `write_fmt` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- `use` imports: `std::fmt::{self, Display}`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
