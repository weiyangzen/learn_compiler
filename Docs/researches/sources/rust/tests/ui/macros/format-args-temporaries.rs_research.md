# Research: sources/rust/tests/ui/macros/format-args-temporaries.rs

## Purpose
This UI test covers `format-args-temporaries` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Empty but this is a necessary part of the repro. Otherwise borrow; checker is fine with 'a dangling at the time that MutexGuard goes out.

## Important APIs/Data Structures
- Built-in or standard macros exercised: `eprint`, `eprintln`, `panic`, `print`, `println`.
- Function contexts: `drop`, `fmt`, `lock`, `main`.
- Named items/types: `Mutex`, `MutexGuard`.

## Control Flow
- Macro invocations such as `eprint`, `eprintln`, `panic`, `print`, `println` drive expansion and diagnostic generation.
- The function item(s) `drop`, `fmt`, `lock`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `std::fmt::{self, Display}`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
