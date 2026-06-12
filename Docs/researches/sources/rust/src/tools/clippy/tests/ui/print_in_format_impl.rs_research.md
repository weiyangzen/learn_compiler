# Research: sources/rust/src/tools/clippy/tests/ui/print_in_format_impl.rs
## Purpose
- This source is a focused Clippy UI coverage for `print_in_format_impl`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 21 expects `print_in_format_impl` near `print!("{}", 1);`; line 24 expects `print_in_format_impl` near `println!("{}", 2);`; line 27 expects `print_in_format_impl` near `eprint!("{}", 3);`; line 30 expects `print_in_format_impl` near `eprintln!("{}", 4);`.

## Important APIs/Data Structures
- Primary lint surface: `print_in_format_impl`.
- Suppressed helper lints: `print_literal`, `write_literal`.
- Imports and external crates: `use std::fmt::{Debug, Display, Error, Formatter}`.
- Defined functions, types, constants, or macros include `fmt`, `main`, `Foo`, `UnnamedFormatter`, `indirect`, `nested`, `WORKS_WITH_NESTED_ITEMS`.
- Important APIs and operations exercised include `println!`, `fmt`, `print!`, `eprint!`, `eprintln!`, `write!`, `writeln!`, `indirect!`, `main`.

## Control Flow
- Drives formatting and printing macros through direct calls and format-trait implementations so Clippy can distinguish intentional output from lint targets.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix`.
- Rust dependencies are visible through imports: `use std::fmt::{Debug, Display, Error, Formatter}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::fmt::{Debug, Display, Error, Formatter}`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- Expected behavior is tied to ``print_in_format_impl``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 7 `//~` expectation marker(s) for `print_in_format_impl`.
- UI directives present: `//@no-rustfix`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

