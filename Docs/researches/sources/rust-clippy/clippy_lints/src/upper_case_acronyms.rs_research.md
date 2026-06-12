# Research: sources/rust-clippy/clippy_lints/src/upper_case_acronyms.rs

## Purpose
Implements `UPPER_CASE_ACRONYMS`, enforcing Rust naming conventions for type, trait, enum, and enum variant identifiers with all-caps acronyms.

## Important APIs/Data Structures
`UpperCaseAcronyms` stores `avoid_breaking_exported_api` and `upper_case_acronyms_aggressive`. Helpers `contains_acronym` and `check_ident` compute lint eligibility and replacement strings.

## Control Flow
`check_item` skips external macros and exported API when configured, then checks type aliases, structs, traits, enums, and private enum variants. Default mode only flags fully uppercase names longer than two characters; aggressive mode scans CamelCase names containing uppercase runs.

## Dependencies
Depends on `clippy_config`, rustc HIR item/visibility APIs, `Ident` spans, `core::mem::replace`, and diagnostics with MaybeIncorrect suggestions.

## Integration Points
Runs as a late naming lint and respects the global API-breaking configuration used by other Clippy naming/refactoring lints.

## Risks
Acronym splitting is heuristic, especially for adjacent acronyms. Suggestions are MaybeIncorrect and visibility filtering means public items may intentionally be skipped.

## Test/Build Signals
Tests should cover structs, traits, aliases, enums and variants, aggressive mode, leading underscores, exported items, macro origins, and adjacent acronyms. Build signal is ordinary late-lint API compatibility.
