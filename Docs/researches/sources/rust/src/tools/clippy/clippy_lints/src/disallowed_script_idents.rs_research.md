# Research: sources/rust/src/tools/clippy/clippy_lints/src/disallowed_script_idents.rs

## Purpose
This module implements `DISALLOWED_SCRIPT_IDENTS`, a restriction lint that warns when identifiers contain Unicode scripts not listed in `allowed-scripts` configuration.

## Important APIs/Data Structures
`DisallowedScriptIdents` stores a whitelist `FxHashSet<Script>`, built by parsing configured script names with `unicode_script::Script::from_full_name`.

## Control Flow
As an `EarlyLintPass`, `check_crate` first respects the lint's effective allow level. It reads the parser symbol gallery, sorts identifiers by span for stable diagnostics, skips ASCII-only identifiers, and emits for the first non-ASCII character whose script extension is not whitelisted.

## Dependencies
The module depends on rustc early lint context, the parser symbol gallery, `unicode_script`, Clippy configuration, and `span_lint`.

## Integration Points
The pass complements rustc's built-in `non_ascii_idents` lint by allowing configured non-Latin scripts while rejecting others. It runs early because it relies on parser-collected symbols.

## Risks
Script-extension classification can be surprising for shared characters, common script characters, or scripts intentionally ignored by Unicode security guidance. Invalid script names are silently absent from the whitelist because of `filter_map`.

## Test/Build Signals
Tests should include ASCII identifiers, allowed non-ASCII scripts, disallowed scripts, mixed-script identifiers, allow-level suppression, invalid configured script names, and deterministic diagnostic ordering by span.
