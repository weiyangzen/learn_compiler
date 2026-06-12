# Research: sources/rust/src/tools/jsondoclint/src/json_find.rs

## Purpose

Finds JSONPath-like selectors pointing to a target JSON value inside a larger JSON tree, primarily for dangling id diagnostics.

## Important APIs/Data Structures

`SelectorPart` is either object field or array index. `Selector` is a vector of parts. `to_jsonpath` renders selectors using dot notation for safe names and bracket syntax for others. `find_selector` recursively searches a `serde_json::Value` tree.

## Control Flow

Recursive search compares the current value first; if unequal, it descends arrays by index and objects by key, pushing and popping selector parts as it goes.

## Dependencies

Depends on `serde_json::Value`, `serde::Serialize`, and formatting utilities.

## Integration Points

Used by `validator.rs` when an id is missing from both `index` and `paths`, so error output can point to references that mention the missing numeric id.

## Risks

Selector rendering notes that bracket escaping is incomplete for edge cases, though rustdoc ids are expected to be simple. Search compares arbitrary JSON values, so repeated numeric ids can produce multiple selectors.

## Test/Build Signals

Unit tests cover a basic nested object/array selector. Validator tests exercise it indirectly through missing-id errors.
