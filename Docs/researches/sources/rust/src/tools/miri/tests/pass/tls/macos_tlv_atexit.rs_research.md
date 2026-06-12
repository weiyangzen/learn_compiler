# Research: sources/rust/src/tools/miri/tests/pass/tls/macos_tlv_atexit.rs

## Purpose
This Darwin-only TLS test checks registration and execution of `_tlv_atexit` destructors.

## Important APIs/data structures
Important APIs are extern `_tlv_atexit`, `register`, `run`, and `std::thread` to exercise TLS cleanup outside the main thread. File-local definitions include `_tlv_atexit`, `register`, `run`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `_tlv_atexit`, `register`, `run`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::thread;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; target-specific flags and cfgs must remain aligned with the intended architecture.

## Test/build signals
Build/test signals are embedded in the test header: `//@only-target: darwin`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
