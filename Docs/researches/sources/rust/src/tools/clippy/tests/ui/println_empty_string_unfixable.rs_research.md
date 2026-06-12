# Research: sources/rust/src/tools/clippy/tests/ui/println_empty_string_unfixable.rs
## Purpose
- This source is a focused Clippy UI coverage touching `match_single_binding` behavior. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 6 expects `println_empty_string` near `fn issue_16167() {`; line 8 expects `println_empty_string` near `println!("" /* comment */);`; line 11 expects `println_empty_string` near `eprintln!("" /* comment */);`; line 14 expects `println_empty_string` near `"");`.

## Important APIs/Data Structures
- Suppressed helper lints: `match_single_binding`.
- Defined functions, types, constants, or macros include `issue_16167`.
- Important APIs and operations exercised include `issue_16167`, `println!`, `eprintln!`.

## Control Flow
- Drives formatting and printing macros through direct calls and format-trait implementations so Clippy can distinguish intentional output from lint targets.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture provides helper definitions consumed by a sibling UI test rather than acting as a standalone lint target.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- The fixture documents cases where an automatic fix is not expected; making the lint machine-applicable would change the test contract.

## Test/Build Signals
- Contains 6 `//~` expectation marker(s) for `println_empty_string`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

