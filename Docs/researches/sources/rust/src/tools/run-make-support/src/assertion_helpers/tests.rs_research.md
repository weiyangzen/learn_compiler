# Research: sources/rust/src/tools/run-make-support/src/assertion_helpers/tests.rs

## Purpose
This file contains unit tests for the assertion helper functions.

## Important APIs/Data Structures
It imports all assertion helpers from the parent module and organizes tests into modules for equality, containment, regex containment, regex non-containment, and count assertions.

## Control Flow
Passing tests call helpers with cases expected to succeed. Failure tests are marked `#[should_panic]` and call helpers with mismatches, ensuring they panic as intended.

## Dependencies
It depends only on the parent `assertion_helpers` module and Rust's unit test harness.

## Integration Points
These tests validate the helpers re-exported by `lib.rs` and used by `CompletedProcess` assertions.

## Risks
The tests cover simple examples and do not exercise directory comparison or diagnostic text formatting in detail.

## Test/Build Signals
`cargo test -p run-make-support assertion_helpers` should pass and confirm both positive and negative assertion paths.
