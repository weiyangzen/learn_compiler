# Research: sources/rust/src/tools/miri/tests/pass/tls/win_tls_callback.rs

## Purpose
This Windows-only pass test verifies TLS callback symbol handling in Miri.

## Important APIs/data structures
Important APIs are the `CALLBACK` static, `tls_callback` function with Windows ABI expectations, and `-Zmiri-ignore-leaks` to avoid unrelated leak noise. File-local definitions include `CALLBACK`, `tls_callback`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `CALLBACK`, `tls_callback`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; target-specific flags and cfgs must remain aligned with the intended architecture.

## Test/build signals
Build/test signals are embedded in the test header: `//@only-target: windows`, `//@compile-flags: -Zmiri-ignore-leaks`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
