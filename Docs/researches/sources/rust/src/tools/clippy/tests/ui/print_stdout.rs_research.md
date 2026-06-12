# Research: sources/rust/src/tools/clippy/tests/ui/print_stdout.rs
## Purpose
- This source is a focused Clippy UI coverage for `print_stdout`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 6 expects `print_stdout` near `println!("Hello");`; line 9 expects `print_stdout` near `print!("Hello");`; line 12 expects `print_stdout` near `print!("Hello {}", "World");`; line 15 expects `print_stdout` near `print!("Hello {:?}", "World");`.

## Important APIs/Data Structures
- Primary lint surface: `print_stdout`.
- Defined functions, types, constants, or macros include `main`.
- Important APIs and operations exercised include `main`, `println!`, `print!`, `assert_eq!`.

## Control Flow
- Drives formatting and printing macros through direct calls and format-trait implementations so Clippy can distinguish intentional output from lint targets.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``print_stdout``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 5 `//~` expectation marker(s) for `print_stdout`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

