# Research: sources/rust/src/tools/clippy/tests/ui/print_literal.rs
## Purpose
- This source is a focused Clippy UI coverage for `print_literal`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 28 expects `print_literal` near `print!("Hello {}", "world");`; line 31 expects `print_literal` near `println!("Hello {} {}", world, "world");`; line 34 expects `print_literal` near `println!("Hello {}", "world");`; line 37 expects `print_literal` near `println!("{} {:.4}", "a literal", 5);`.

## Important APIs/Data Structures
- Primary lint surface: `print_literal`.
- Suppressed helper lints: `uninlined_format_args`, `literal_string_with_formatting_args`.
- Defined functions, types, constants, or macros include `main`, `issue_13959`, `issue_14930`, `issue_15576`.
- Important APIs and operations exercised include `main`, `print!`, `println!`, `stringify!`, `file!`, `issue_13959`, `issue_14930`, `issue_15576`.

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
- Expected behavior is tied to ``print_literal``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 25 `//~` expectation marker(s) for `print_literal`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

