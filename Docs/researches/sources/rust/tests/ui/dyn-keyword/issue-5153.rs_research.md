# Research: sources/rust/tests/ui/dyn-keyword/issue-5153.rs

## Purpose
This UI test covers `dyn` keyword parsing, edition lints, bare trait object suggestions, or macro interactions involving `dyn`. The file-specific focus is `issue-5153.rs` (issue 5153). It carries expected diagnostics such as `ERROR: no method named `foo` found for reference `&dyn Foo` in the current scope`.

## Important APIs/Data Structures
- Types/traits/unions: `Foo`.
- Functions/methods: `foo`, `main`.
- Impl blocks of interest: `Foo for isize`.
- Expected diagnostics: `ERROR: no method named `foo` found for reference `&dyn Foo` in the current scope`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates lexer/parser edition handling, macro expansion hygiene, bare-trait-object linting, and migration diagnostics for `dyn`.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- edition lint tests can be affected by macro hygiene and migration lint level changes.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 12 line(s), so review should focus on the local regression rather than broad project behavior.
