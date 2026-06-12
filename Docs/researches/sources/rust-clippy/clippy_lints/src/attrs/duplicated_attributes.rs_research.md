# Research: sources/rust-clippy/clippy_lints/src/attrs/duplicated_attributes.rs

## Purpose
This file detects duplicated attributes and duplicated nested meta attributes.

## Important APIs/data structures
Public `check(cx, attrs)` builds an `FxHashMap<String, Span>`. Helpers `check_duplicated_attr` and `emit_if_duplicated` normalize attribute paths, values, and parent nesting into string keys. It uses `path_to_string` and `itertools::join`.

## Control flow
The checker iterates attributes, descends recursively into meta item lists, skips expansion-originated attributes and known exceptions (`doc`, `cfg_attr_trace`, `rustc_on_unimplemented`, `reason`, some complex cfg traces), and emits a diagnostic with a note pointing to the first definition when a key repeats.

## Dependencies
It depends on rustc AST attributes/meta items, spans, symbols, and parent lint `DUPLICATED_ATTRIBUTES`.

## Integration points
Called from the attrs lint dispatcher for each item’s attribute list.

## Risks
Key construction is string-based and deliberately skips complex cfg conditions. False negatives are accepted for cases where equivalence is hard to prove.

## Test/build signals
UI tests should cover duplicate plain attributes, duplicate name-value attributes, nested meta duplicates, ignored doc/reason cases, and macro exclusions.
