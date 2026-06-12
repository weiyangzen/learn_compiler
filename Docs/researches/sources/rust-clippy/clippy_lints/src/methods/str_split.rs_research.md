# Research: sources/rust-clippy/clippy_lints/src/methods/str_split.rs

## Purpose
Detects string split calls with predicates or patterns that have simpler dedicated string methods.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving method call context and split arguments.

## Control Flow
The check inspects the split argument and receiver type. When it recognizes a simpler equivalent, it emits `STR_SPLIT` with a suggestion targeting a more direct method or pattern.

## Dependencies
Uses HIR expression matching, type checks for string receivers, source snippets, and diagnostic helpers.

## Integration Points
Called by the parent methods lint for string `split` candidates and emits the imported lint constant.

## Risks
String pattern APIs have subtly different behavior for empty patterns, char predicates, and closures, so the lint must stay conservative.

## Test/Build Signals
Tests should include string receivers, char and closure patterns, non-string receivers, edge-case patterns, and suggestion applicability.
