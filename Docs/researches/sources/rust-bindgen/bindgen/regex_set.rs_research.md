# Research: sources/rust-bindgen/bindgen/regex_set.rs

## Purpose
This module wraps `regex::RegexSet` for bindgen's allowlist, blocklist, and style-selection patterns, with optional tracking of regexes that never matched generated items.

## Important APIs/data structures
`RegexSet` stores raw pattern strings in `items`, per-pattern `matched` flags in `Cell<bool>`, an optional compiled `regex::RegexSet`, and a `record_matches` flag. Public crate APIs include `insert`, `get_items`, `unmatched_items`, `build`, optional `build_with_diagnostics`, and `matches`.

## Control flow
Patterns are inserted as strings and invalidate the compiled set. `build_inner` wraps each pattern as `^(pattern)$`, compiles them, and optionally emits diagnostics for invalid regexes under the experimental feature. `matches` returns false until compiled, fast-paths `is_match` when tracking is disabled, and otherwise marks each matching pattern.

## Dependencies
It depends on the external `regex` crate, `std::cell::Cell`, bindgen warning logging, and experimental diagnostics types when enabled.

## Integration points
`BindgenOptions` owns many `RegexSet` fields for allowlisting, blocklisting, enum styles, alias styles, ABI overrides, and derive suppression. Unmatched-item reporting depends on `record_matches`.

## Risks
Callers must build before matching; otherwise every match returns false. Pattern anchoring means inputs must match the full name. Invalid regexes disable the whole compiled set, and wildcard `*` is explicitly treated as invalid with a help note under diagnostics.

## Test/build signals
Useful signals are option roundtrip tests, invalid-regex diagnostic tests under experimental builds, and generation tests that expect allowlist/blocklist matches or unmatched-pattern warnings.
