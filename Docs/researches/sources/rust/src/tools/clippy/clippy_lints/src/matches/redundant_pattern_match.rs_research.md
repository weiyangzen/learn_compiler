# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/redundant_pattern_match.rs

## Purpose
Replaces redundant pattern matching over `Result`, `Option`, `Poll`, `IpAddr`, and booleans with predicate methods such as `is_ok`, `is_none`, `is_ready`, `is_ipv4`, or with the condition itself.

## Important APIs/Data Structures
Public entry `check_matches_true`; crate-visible entries are invoked as `check`, `check_match`, and `check_if_let` by the dispatcher. Helpers include `find_if_let_true`, `find_match_true`, `find_method_and_type`, `find_method_sugg_for_if_let`, `found_good_method`, `get_good_method`, `is_pat_variant`, `find_good_method_for_match`, and `find_good_method_for_matches_macro`.

## Control Flow
The code classifies patterns against lang items and known ADTs, derives the matching predicate and whether the logic must be negated, builds snippets with drop-order safeguards, and handles boolean literal cases. `matches!` macro expansions get a special path that can suggest the condition directly for simple true/false tests.

## Dependencies
Uses `clippy_utils` pattern/macro/drop-order helpers, `MaybeDef`/`MaybeTypeckRes`, HIR lang items, type parameters, `Sugg`, source snippets, and rustc `Res`/`DefKind` resolution.

## Integration Points
The dispatcher calls it for normal matches, match-like macro expansions, if-let, while-let/generic expressions, and boolean-producing match forms. It shares semantic space with `MATCH_LIKE_MATCHES_MACRO`, so ordering and MSRV gates in `mod.rs` affect its diagnostics.

## Risks
Changing `if let` to a method call can alter drop order for matched temporaries; the implementation explicitly checks ordered-drop hazards but this remains the major correctness risk. Pattern classification over lang items must track Rust library evolution.

## Test/Build Signals
UI tests should cover every supported type family, negated predicates, `matches!` macro forms, boolean patterns, generic `Option`/`Result` types, and ordered-drop suppression cases.
