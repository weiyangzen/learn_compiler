# Research: sources/rust/src/tools/miri/tests/pass/tls/windows-tls.rs

## Purpose
This Windows-only test exercises raw Win32 TLS APIs through extern declarations.

## Important APIs/data structures
Important APIs are `TlsAlloc`, `TlsSetValue`, `TlsGetValue`, `TlsFree`, `c_void`, and null pointer handling. File-local definitions include `TlsAlloc`, `TlsSetValue`, `TlsGetValue`, `TlsFree`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `TlsAlloc`, `TlsSetValue`, `TlsGetValue`, `TlsFree`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ffi::c_void;`, `use std::ptr;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; target-specific flags and cfgs must remain aligned with the intended architecture.

## Test/build signals
Build/test signals are embedded in the test header: `//@only-target: windows # this directly tests windows-only functions`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
