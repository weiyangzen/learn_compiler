# Research: sources/rust/src/tools/jsondoclint/src/validator.rs

## Purpose

Walks a `rustdoc_json_types::Crate` graph and validates that ids exist, have context-appropriate kinds, and important structural references are consistent.

## Important APIs/Data Structures

`Validator` stores errors, the typed crate, raw JSON, a todo worklist, seen ids, and missing ids. `PathKind` distinguishes trait and type paths. Many `check_*` functions mirror rustdoc JSON schema nodes; `add_*` functions enqueue ids after kind validation.

## Control Flow

`check_crate` starts from the root module id, graph-traverses reachable index items, checks each item according to `ItemEnum`, validates paths entries for local ids, and reports missing ids with selectors found in the raw JSON. Type, generics, bounds, where predicates, functions, impls, variants, and modules are recursively checked.

## Dependencies

Depends on `rustdoc_json_types`, `serde_json::Value`, `HashSet`, local `Kind`, `Error`, `ErrorKind`, and `json_find`.

## Integration Points

The validator is the core of `jsondoclint` and is invoked by the CLI and unit tests. It enforces cross-reference invariants that serde schema validation alone cannot catch.

## Risks

It relies on `LOCAL_CRATE_ID == 0`, noted as a rustc implementation detail. Worklist order is hash-set based. New schema variants or semantic rules require updates. Missing-id selector search asserts at least one raw JSON selector exists.

## Test/Build Signals

Unit tests cover missing links, local paths without index entries, missing path entries, and the local crate id assumption. Broader signals include rustdoc-json schema compile errors and CI failures on generated JSON.
