# Research: sources/rust-clippy/clippy_lints/src/disallowed_script_idents.rs

## Purpose
Implements `DISALLOWED_SCRIPT_IDENTS`, an early lint that rejects identifiers containing Unicode scripts outside the configured allow list.

## Important APIs/Data Structures
`DisallowedScriptIdents` stores a `FxHashSet<unicode_script::Script>`. The pass reads `cx.sess().psess.symbol_gallery.symbols`, sorts symbols by `Span`, and uses `UnicodeScript::script_extension`.

## Control Flow
`check_crate` first checks the lint level and exits if allowed. It then scans all interned symbols with source spans, skips ASCII-only identifiers, and finds the first non-ASCII character whose script extension is not whitelisted. The diagnostic names the identifier and disallowed script.

## Dependencies
Depends on `clippy_config::Conf::allowed_scripts`, rustc early lint context, symbol gallery internals, and the `unicode_script` crate.

## Integration Points
This is an early lint because it works from parsed symbols rather than typed HIR. It complements rustc's `non_ascii_idents` lint while allowing configured non-Latin scripts.

## Risks
Invalid script names silently do not enter the whitelist. Script extension semantics can allow characters through if any extension is allowed.

## Test/Build Signals
Tests should cover ASCII fast path, allowed Cyrillic/Latin examples, disallowed Japanese or mixed scripts, lint-level allow behavior, and config spelling of Unicode script names.
