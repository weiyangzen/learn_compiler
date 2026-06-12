# Research: sources/rust/library/std/src/sys/pal/sgx/libunwind_integration.rs

## Purpose
This file exports SGX-specific symbols required by libunwind. It provides lock and error-printing callbacks that C libunwind code can call during unwinding.

## Important APIs and Data Structures
The exported symbols are `__rust_rwlock_rdlock`, `__rust_rwlock_wrlock`, `__rust_rwlock_unlock`, and `__rust_print_err`. The implementation uses `crate::sys::sync::RwLock` and a local `EINVAL` constant. A const assertion verifies that the bit pattern used by libunwind for static `RwLock` initialization still matches `RwLock::new()`.

## Control Flow
Each lock function checks for null pointers, returning `EINVAL` on null. Read-lock and write-lock both acquire a write lock because unlock cannot distinguish read from write mode. `__rust_print_err` ignores negative lengths, builds a byte slice, truncates at the first NUL byte, decodes UTF-8, and prints to stderr.

## Dependencies
The file depends on `RwLock`, `slice`, and `str`. It is excluded from tests with `#![cfg(not(test))]` because it exports runtime symbols.

## Integration Points
The symbol names are referenced by the SGX target specification through pre-link arguments and must remain synchronized with libunwind's `UnwindRustSgx.h` expectations.

## Risks
The largest risk is ABI or symbol drift with libunwind. The write-lock-for-read-lock simplification is correct for unwinding but can serialize more than expected. `__rust_print_err` trusts C-provided pointer and length after basic length validation.

## Test and Build Signals
The const initializer assertion is a build-time signal for `RwLock` layout compatibility. Runtime validation depends on SGX unwinding and linking against libunwind.
