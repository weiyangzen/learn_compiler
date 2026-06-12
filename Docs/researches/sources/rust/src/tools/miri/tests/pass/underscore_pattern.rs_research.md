# Research: sources/rust/src/tools/miri/tests/pass/underscore_pattern.rs

## Purpose
This test validates that underscore patterns do not read invalid or dangling values unnecessarily.

## Important APIs/data structures
Important APIs/data structures include `ptr`, invalid pointer construction, enum `Uninit`, several `dangling_*` and `invalid_*` helpers, and the never type. File-local definitions include `main`, `dangling_match`, `invalid_match`, `Uninit`, `dangling_let`, `invalid_let`, `dangling_let_type_annotation`, `invalid_let_type_annotation`, `never`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `dangling_match`, `invalid_match`, `Uninit`, `dangling_let`, `invalid_let`, `dangling_let_type_annotation`, `invalid_let_type_annotation`, `never`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ptr;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build/test signals are embedded in the test header: `#![feature(never_type)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
