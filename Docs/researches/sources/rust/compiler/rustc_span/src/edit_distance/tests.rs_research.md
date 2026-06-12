# Research: sources/rust/compiler/rustc_span/src/edit_distance/tests.rs

## Purpose
`edit_distance/tests.rs` is the unit-test companion for `edit_distance.rs`. It locks down Unicode behavior, distance-limit behavior, substring-aware scores, candidate matching, case-insensitive matching, sorted-word fallback, and the exact restricted Damerau-Levenshtein semantics.

## Important APIs/Data Structures
- `test_edit_distance` exercises `edit_distance` with every valid Unicode scalar value and with multibyte accented text.
- `test_edit_distance_limit` verifies that distances above the supplied limit return `None`.
- `test_method_name_similarity_score` covers `edit_distance_with_substrings`.
- `test_find_best_match_for_name` covers `find_best_match_for_name` using interned `Symbol` values.
- `test_precise_algorithm` distinguishes the implementation from plain Levenshtein and unrestricted Damerau-Levenshtein.
- `create_default_session_globals_then` provides the `Symbol` interner environment required by the matching tests.

## Control Flow
The tests import the parent module through `use super::*`, so they directly call private and public module functions available to child modules. The Unicode agnosticity loop converts every valid `char` into a one-character string and requires identity distance to be zero, catching byte-length based mistakes.

The best-match test creates a default rustc-span session, interns candidate and lookup symbols, and checks the ranking behavior across close matches, no-match cases, uppercase/lowercase equivalence, explicit distance limits, and underscore-word reordering.

The final precision test asserts that `ab` to `ba` is not treated as Levenshtein distance two, and that `abde` to `bcaed` produces the restricted Damerau-Levenshtein distance four rather than unrestricted distance three.

## Dependencies
- The test module depends on the parent `edit_distance.rs` functions.
- `crate::Symbol` and `crate::create_default_session_globals_then` are needed for interned-symbol matching.
- `#![allow(rustc::symbol_intern_string_literal)]` suppresses rustc lint noise around test string interning.

## Integration Points
- These tests are compiled only for the `rustc_span` crate's test configuration.
- They document behavior expected by diagnostic suggestion code without depending on higher-level diagnostics.
- The session-global wrapper mirrors real rustc use of the symbol interner.

## Risks
- The exhaustive Unicode scalar loop is broad and may be relatively expensive, but it provides strong coverage against byte-indexing regressions.
- The tests encode the current restricted algorithm; replacing it with a different valid edit-distance algorithm requires deliberate test updates.
- Candidate ranking tests are small and do not cover large, ambiguous diagnostic candidate sets.
- Because this is a child module, private implementation changes can affect tests directly even if public behavior remains stable.

## Test/Build Signals
- `cargo test -p rustc_span edit_distance` or the repository's equivalent rustc test invocation should run these unit tests.
- Failures in `test_precise_algorithm` signal an algorithmic semantic change, not merely a ranking tweak.
- Failures in `test_find_best_match_for_name` often indicate a `Symbol` interner/session setup issue or candidate-priority regression.
