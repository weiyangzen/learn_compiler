# Research: sources/rust/compiler/rustc_interface/src/tests.rs

## Purpose

This file is the unit-test suite for `rustc_interface` session/config behavior, with heavy focus on dependency-tracking hashes. It verifies which compiler options affect crate hashes, which affect only non-crate incremental hashes, which are intentionally untracked, and how CLI parsing feeds configuration such as `--test`, lint levels, and editions.

## Important APIs/Data Structures

- `sess_and_cfg(args, f)` constructs an `EarlyDiagCtxt`, parses rustc options, builds a `Session`, computes target/source-map inputs, builds `Cfg`, and passes them to a closure under session globals.
- `new_public_extern_entry`, `optgroups`, and `mk_map` are helpers for test fixture construction.
- `assert_same_hash`, `assert_different_hash`, and `assert_non_crate_hash_different` encode the expected distinction between crate hash and non-crate dependency-tracking hash.
- The tests exercise `Options`, `OutputTypes`, `Externs`, lint options, search paths, native libraries, `CodegenOptions`, top-level options, `UnstableOptions`, and edition parsing.

## Control Flow

Most tests create default `Options`, mutate specific fields, and compare `dep_tracking_hash(true)` and `dep_tracking_hash(false)`. Construction-order tests build semantically equivalent data in different orders to assert whether hashing should normalize order or preserve it. `sess_and_cfg` tests take a more integrated route through option parsing, target config, source-map inputs, `build_session`, `parse_cfg`, and `build_configuration`.

The large codegen and unstable option tests use local macros named `tracked`, `untracked`, and `tracked_no_crate_hash` to document and enforce each field's expected tracking class. `test_edition_parsing` validates default edition and CLI parsing for `--edition=2018`.

## Dependencies

The suite depends on `rustc_session` option parsing/building, target specs, source-map setup, diagnostics, native library/search-path structures, lint levels, and many config enums. It also depends on `crate::interface::{initialize_checked_jobserver, parse_cfg}`.

## Integration Points

These tests guard incremental compilation correctness because dependency hashes decide when cached results can be reused. They also document the public behavior of CLI options such as `--test`, `--cfg`, lint caps, output files, native libraries, target/codegen switches, and unstable flags.

## Risks

- Adding or reclassifying compiler options without updating these tests can produce stale incremental caches or unnecessary rebuilds.
- Order normalization is subtle: extern paths and search paths are expected to hash independently of some construction orders, while lints/native libs preserve order in some cases.
- The test file permits `rustc::bad_opt_access`, so it can directly manipulate fields that production code should access through wrappers.

## Test/Build Signals

The file itself is the primary signal and should be covered by `x test compiler/rustc_interface`. Broader incremental suites are relevant when a hash expectation changes, because unit tests can confirm hash bits while integration tests confirm cache reuse behavior.
