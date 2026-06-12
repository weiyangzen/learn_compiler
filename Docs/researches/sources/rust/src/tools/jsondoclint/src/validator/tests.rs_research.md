# Research: sources/rust/src/tools/jsondoclint/src/validator/tests.rs

## Purpose

Contains regression tests for `jsondoclint::Validator` error reporting and crate-id assumptions.

## Important APIs/Data Structures

`check` serializes a constructed `Crate` to raw JSON, runs `Validator::check_crate`, and compares exact errors. Tests build small `rustdoc_json_types::Crate` values using `FxHashMap`.

## Control Flow

Tests cover a missing id in item links, a local id present in `paths` but absent from `index`, a resolved type path missing from `paths`, and a should-panic case when the root crate id differs from `LOCAL_CRATE_ID`.

## Dependencies

Depends on `rustdoc_json_types`, `rustc_hash`, the parent `Validator`, and `json_find::SelectorPart`.

## Integration Points

Protects the core validator behavior used by the CLI, especially diagnostic selector generation and custom error messages.

## Risks

Tests assert exact error ordering and message strings, so harmless diagnostic wording changes can require updates. They cover only small handcrafted crate graphs.

## Test/Build Signals

`cargo test` for `jsondoclint` should run these; failures point to validator behavior, schema construction changes, or local crate id assumptions.
