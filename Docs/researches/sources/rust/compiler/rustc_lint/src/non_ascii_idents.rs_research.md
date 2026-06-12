# Research: sources/rust/compiler/rustc_lint/src/non_ascii_idents.rs

## Purpose

`non_ascii_idents.rs` implements crate-level Unicode identifier security and style lints: `non_ascii_idents`, `uncommon_codepoints`, `confusable_idents`, and `mixed_script_confusables`.

## Important APIs and Data Structures

The pass is `NonAsciiIdents`, an `EarlyLintPass` using the parser session's `symbol_gallery`. It uses `unicode_security::GeneralSecurityProfile`, `IdentifierType`, confusable skeletons, `AugmentedScriptSet`, `FxIndexMap`, `UnordMap`, and ordered `BTreeMap` reporting. Diagnostic payloads are `IdentifierNonAsciiChar`, `IdentifierUncommonCodepoints`, `ConfusableIdentifierPair`, and `MixedScriptConfusables`.

## Control Flow

`check_crate` first reads lint levels and exits if every related lint is allowed. It sorts collected symbols by span, emits `NON_ASCII_IDENTS` for non-ASCII symbols, and optionally emits uncommon-codepoint diagnostics grouped by Unicode identifier type. If any non-ASCII identifier exists, it optionally builds a skeleton map to find visually confusable identifiers. It also tracks script-set usage: non-confusable characters verify a script set, while suspicious-only script sets are later compared against verified sets and reported in sorted order.

## Dependencies

It depends on early lint context, session symbol tracking, Unicode security algorithms, span ordering, and typed diagnostics in `lints.rs`.

## Integration Points

This is a crate-level lint suite. It integrates with parser symbol collection rather than walking each identifier callback, which lets it compare identifiers globally.

## Risks

Unicode tables can change, so future behavior may shift. Symbol-gallery completeness is critical. Confusable reporting must stay deterministic despite unordered maps, which explains explicit sorting.

## Test/Build Signals

Build validates Unicode API usage. Tests should cover ASCII bypass, each uncommon category, skeleton collisions, mixed-script verified versus suspicious cases, lint-level allow short-circuiting, and deterministic diagnostic ordering.
