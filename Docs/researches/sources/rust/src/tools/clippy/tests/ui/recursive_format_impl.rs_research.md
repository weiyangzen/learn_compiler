# Research: sources/rust/src/tools/clippy/tests/ui/recursive_format_impl.rs
## Purpose
- This source is a focused Clippy UI coverage for `recursive_format_impl`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 33 expects `recursive_format_impl` near `write!(f, "{}", self.to_string())`; line 78 expects `recursive_format_impl` near `write!(f, "{}", self)`; line 88 expects `recursive_format_impl` near `write!(f, "{}", &self)`; line 95 expects `recursive_format_impl` near `write!(f, "{:?}", &self)`.

## Important APIs/Data Structures
- Primary lint surface: `recursive_format_impl`.
- Suppressed helper lints: `borrow_deref_ref`, `deref_addrof`, `inherent_to_string_shadow_display`, `useless_borrows_in_formatting`, `to_string_in_format_args`, `uninlined_format_args`.
- Imports and external crates: `use std::fmt`.
- Defined functions, types, constants, or macros include `fmt`, `to_string`, `deref`, `main`, `A`, `C`, `G`, `H`, `H2`, `I`, `I2`, `I3`.
- Important APIs and operations exercised include `fmt`, `self.to_string`, `write!`, `a.to_string`, `trait`, `to_string`, `String::from`, `E`, `Self::E`, `string.to_string`, `deref`, `Node`, `Tree::Node`, `children.iter`.

## Control Flow
- Drives formatting and printing macros through direct calls and format-trait implementations so Clippy can distinguish intentional output from lint targets.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::fmt`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::fmt`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``recursive_format_impl``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 10 `//~` expectation marker(s) for `recursive_format_impl`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

