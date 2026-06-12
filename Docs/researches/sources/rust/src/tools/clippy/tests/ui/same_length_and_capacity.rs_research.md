# Research: sources/rust/src/tools/clippy/tests/ui/same_length_and_capacity.rs
## Purpose
- This source is a focused Clippy UI coverage for `same_length_and_capacity`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 10 expects `same_length_and_capacity` near `let _reconstructed_vec = unsafe { Vec::from_raw_parts(ptr, len, len) };`; line 23 expects `same_length_and_capacity` near `let _reconstructed_string = unsafe { String::from_raw_parts(string_ptr, string_len, string_len) };`.

## Important APIs/Data Structures
- Primary lint surface: `same_length_and_capacity`.
- Defined functions, types, constants, or macros include `main`.
- Important APIs and operations exercised include `main`, `Vec::with_capacity`, `my_vec.extend`, `my_vec.into_raw_parts`, `Vec::from_raw_parts`, `String::from`, `my_string.into_raw_parts`, `String::from_raw_parts`.

## Control Flow
- The file is mostly declarative and relies on attributes, type definitions, or macro expansion rather than complex runtime flow.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.
- Expected behavior is tied to ``same_length_and_capacity``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 2 `//~` expectation marker(s) for `same_length_and_capacity`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

