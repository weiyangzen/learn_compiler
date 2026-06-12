# Research: sources/rust/src/tools/miri/tests/pass/zst.rs

## Purpose
This pass test exercises zero-sized type returns, uses, and permissive-provenance handling.

## Important APIs/data structures
Important data structures are ZST `A`, `zst_ret`, `use_zst`, and `main` pointer/provenance-sensitive paths. File-local definitions include `A`, `zst_ret`, `use_zst`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `A`, `zst_ret`, `use_zst`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmiri-permissive-provenance`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
