# Research: sources/rust/library/std/src/sys/helpers/small_c_string.rs

## Purpose
Provides efficient conversion of byte paths or byte slices into temporary NUL-terminated `CStr` values for Unix-like syscalls.

## Important APIs/Data Structures
Important APIs are `run_path_with_cstr`, `run_with_cstr`, unsafe `run_with_cstr_stack`, and `run_with_cstr_allocating`. `MAX_STACK_ALLOCATION` selects stack versus heap allocation, and `NUL_ERR` standardizes embedded-NUL failures.

## Control Flow
Small inputs are copied into a stack `MaybeUninit<[u8; N]>`, a trailing NUL is written, and `CStr::from_bytes_with_nul` validates there are no embedded NULs before invoking the erased closure. Larger inputs use `CString::new` on the cold allocating path.

## Dependencies
Depends on `CStr`, `CString`, `MaybeUninit`, `Path::as_encoded_bytes`, pointer copying, and slice construction.

## Integration Points
Used by syscall-oriented modules such as networking name lookup to pass Rust strings or paths to C APIs without monomorphizing every closure call site.

## Risks
Risks include unsafe stack buffer lifetime/provenance, embedded NUL rejection, keeping stack allocation below probe-frame thresholds, and the espidf smaller stack limit.

## Test/Build Signals
Signals include tests for stack and heap success/failure paths plus benches for the boundary at 383/384 bytes.
