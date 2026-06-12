# Research: sources/rust/src/tools/clippy/tests/ui/redundant_slicing.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_slicing`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 10 expects `redundant_slicing` near `let _ = &slice[..]; // Redundant slice`; line 16 expects `redundant_slicing` near `let _ = &(&*v)[..]; // Outer borrow is redundant`; line 34 expects `redundant_slicing` near `let _ = &m!(slice)[..];`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_slicing`.
- Suppressed helper lints: `deref_by_slicing`.
- Imports and external crates: `use std::io::Read`.
- Defined functions, types, constants, or macros include `main`, `m`, `m2`, `S`.
- Important APIs and operations exercised include `main`, `m!`, `m2!`, `read_to_end`, `unwrap`.

## Control Flow
- Top-level flow is organized around ``m`, `m2`, `S`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::io::Read`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::io::Read`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``redundant_slicing``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `redundant_slicing`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

