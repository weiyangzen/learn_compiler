# Research: sources/rust/src/tools/clippy/clippy_lints/src/upper_case_acronyms.rs

## Purpose
This file implements `UPPER_CASE_ACRONYMS`, a style lint for type and variant names containing all-uppercase acronyms that violate CamelCase convention.

## Important APIs/Data Structures
- `UpperCaseAcronyms` stores `avoid_breaking_exported_api` and `upper_case_acronyms_aggressive`.
- `contains_acronym` detects runs of uppercase ASCII letters.
- `check_ident` computes replacement casing and emits suggestions for identifiers.

## Control Flow
The pass checks item identifiers for structs, enums, type aliases, traits, and variants while respecting exported API configuration. By default it lints fully uppercase identifiers longer than two bytes; in aggressive mode it also lints CamelCase names containing uppercase acronym runs. Suggestions lowercase the acronym portion while preserving the leading letter pattern as much as possible.

## Dependencies
It uses Clippy configuration, rustc HIR item/variant metadata, effective visibility through `LintContext`, and identifier spans.

## Integration Points
The lint is a late pass because it needs visibility data to avoid exported API changes when configured. It plugs into naming-style Clippy diagnostics.

## Risks
The acronym splitting heuristic is ASCII-focused and cannot always disambiguate adjacent acronyms, a known limitation. Suggestions on public APIs can be breaking and are guarded by config.

## Test/Build Signals
Tests should cover fully uppercase names, aggressive mode, leading underscores, adjacent acronyms, enum variants, public/private visibility, and config toggles. Build signals involve HIR item kind or visibility API changes.
