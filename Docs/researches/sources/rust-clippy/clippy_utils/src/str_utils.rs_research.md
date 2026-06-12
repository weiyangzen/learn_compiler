# Research: sources/rust-clippy/clippy_utils/src/str_utils.rs

## Purpose
This module contains Unicode-aware string-index and naming helpers for Clippy lint logic. It focuses on camel-case component detection, common-prefix/suffix counts, and simple snake/camel case conversions.

## Important APIs/data structures
`StrIndex` stores both character and byte offsets for safe slicing. `StrCount` stores matching character and byte counts. Public functions include `camel_case_until`, `camel_case_start`, `camel_case_start_from_idx`, `camel_case_indices`, `camel_case_split`, `count_match_start`, `count_match_end`, `to_snake_case`, and `to_camel_case`.

## Control flow
Camel-case detection scans characters while tracking byte positions, switching between uppercase and lowercase states. `camel_case_indices` repeatedly finds component starts and `camel_case_split` converts those offsets into string slices. Match counters zip character streams from the front or back and return both character and byte totals. Case conversion walks characters and inserts/removes underscores around uppercase transitions.

## Dependencies
The file uses only Rust standard-library string and character APIs. It does not depend on rustc internals.

## Integration points
Lint implementations can use these helpers for naming conventions, similarity checks, and suggestion construction where Unicode byte offsets must remain valid. They are especially useful when a lint needs to slice identifiers or report component-level casing.

## Risks
The case conversions are intentionally simple and not full Rust identifier style engines. `to_camel_case` returns the original string if it sees uppercase input, so callers should understand that it is a snake-to-camel helper. Unicode case mappings can expand to multiple chars, and byte/char offsets must be used carefully by callers.

## Test/build signals
The module has targeted unit tests for camel-case start/end/split behavior, including non-ASCII characters. Doctest-style examples in comments describe expected behavior for the public helpers.
