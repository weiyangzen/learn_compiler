# Research: sources/rust/src/tools/jsondoclint/src/json_find/tests.rs

## Purpose

Tests selector discovery for `json_find` on a nested JSON object containing an array value.

## Important APIs/Data Structures

`basic_find` constructs JSON with `index.4.inner.items[0] == "1"`, calls `find_selector`, and expects the exact field/index selector sequence.

## Control Flow

The test exercises recursive descent through object fields and array indexes, plus equality matching on a string leaf.

## Dependencies

Depends on the parent module's `find_selector` and `SelectorPart` plus `serde_json::json!`.

## Integration Points

Protects the diagnostic location machinery used by `jsondoclint` missing-id errors.

## Risks

It does not cover multiple matches, unsafe JSONPath field names, root matches, or absent needles.

## Test/Build Signals

`cargo test` for `jsondoclint` should run this; failures indicate selector traversal regressions.
