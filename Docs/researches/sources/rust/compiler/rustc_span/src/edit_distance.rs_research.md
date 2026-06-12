# Research: sources/rust/compiler/rustc_span/src/edit_distance.rs

## Purpose
`edit_distance.rs` provides Unicode-aware string distance and best-match utilities used for diagnostics and suggestions. Its core distance implementation is a restricted Damerau-Levenshtein algorithm with an early cutoff limit, plus a substring-aware scoring variant for names where embedded words matter.

## Important APIs/Data Structures
- `edit_distance(a, b, limit)` returns `Some(distance)` when the restricted edit distance is within `limit`, otherwise `None`.
- `edit_distance_with_substrings(a, b, limit)` discounts length differences for meaningful substring matches while rejecting very large length mismatches.
- `find_best_match_for_name(candidates, lookup, dist)` chooses a closest `Symbol` candidate by case-insensitive exact match, edit distance, then sorted-word fallback.
- `find_best_match_for_name_with_substrings` uses the substring-aware scoring path.
- `find_best_match_for_names` evaluates multiple lookup symbols and returns the candidate with the lowest actual edit distance among successful matches.
- Private helpers `find_best_match_for_name_impl`, `find_match_by_sorted_words`, and `sort_by_words` implement the shared matching policy.

## Control Flow
`edit_distance` collects both inputs as `char` vectors, swaps them so the second vector is shorter, rejects immediately if the minimum possible distance exceeds the limit, strips common prefixes and suffixes, and then fills three dynamic-programming rows. Each cell considers deletion, insertion, substitution, and adjacent transposition; after each row the buffers rotate to reuse allocations.

The substring scoring function counts characters, computes the regular edit distance with a limit expanded by the length difference, subtracts that length difference, and then adjusts the score based on whether one word is more than twice as long as the other.

Best-match lookup first checks uppercase-normalized equality. It then walks candidates using either regular or substring-aware distance, tightening the accepted distance as better matches appear. For substring scoring ties, it reruns regular edit distance over the tied candidates. If no distance match remains, it compares sorted underscore-separated word lists.

## Dependencies
- `crate::Symbol` supplies interned string candidates and lookup values.
- `std::cmp` and `std::mem` support scoring and vector swapping.
- The test module is included through `#[cfg(test)] mod tests`.

## Integration Points
- Diagnostics can use these functions to suggest corrected identifiers, lint names, methods, or similarly structured compiler-facing names.
- `Symbol` inputs avoid repeated ownership conversion at call sites while still allowing string access through `as_str()`.
- `find_best_match_for_names` is designed for prefixed names such as tool-qualified lint names where one lookup string may include extra namespace material.

## Risks
- The algorithm is explicitly restricted Damerau-Levenshtein, not unrestricted Damerau-Levenshtein; callers must not rely on unrestricted distances.
- The default limit is roughly one third of the lookup length, so short strings have intentionally strict matching behavior.
- `to_uppercase()` can allocate and may expand some Unicode characters; this is acceptable for cold diagnostic paths but not a hot parser path.
- The substring scoring policy is heuristic and can prefer different matches than raw edit distance.
- `find_best_match_for_name_impl` tightens `dist` to `d - 1` in the regular path, relying on `Some(0)` being handled before subtraction.

## Test/Build Signals
- `edit_distance/tests.rs` validates Unicode character handling, cutoff behavior, substring scoring, best-match selection, case-insensitive matching, sorted-word fallback, and the precise restricted algorithm.
- Rust unit tests require session globals for `Symbol::intern` based matching.
- Diagnostic suggestion tests elsewhere should catch ranking regressions when candidate sets are realistic.
