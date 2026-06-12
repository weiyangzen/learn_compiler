# Research: sources/rust/library/std/src/sys/pal/sgx/abi/usercalls/raw.rs

## Purpose
This file defines the raw Fortanix SGX usercall calling layer. It exposes ABI constants and types, converts Rust values to CPU-register-sized arguments, invokes the `usercall` external symbol, and macro-generates one raw function per ABI usercall.

## Important APIs and Data Structures
`do_usercall` is the core unsafe operation. It accepts a nonzero usercall number, four register arguments, and an abort flag, then returns two registers. `RegisterArgument` converts primitive, pointer, boolean, and `Option<NonNull<T>>` values to or from `u64`. `ReturnValue` interprets the two-register return pair. `Usercalls` is a generated non-exhaustive enum whose discriminants are ABI usercall numbers.

## Control Flow
The `invoke_with_usercalls!(define_usercalls)` macro supplies the ABI usercall list. `define_usercalls!` creates the enum and delegates each function signature to `enclave_usercalls_internal_define_usercalls!`. The generated functions convert arguments, call `do_usercall`, and translate returned registers according to the declared return type. Return type `!` sets the abort flag and aborts if re-entered.

## Dependencies
The file re-exports `fortanix_sgx_abi::*` and uses `NonZero` and `NonNull`. It depends on ABI macros available in scope and on runtime assertion helpers such as `rtassert!`, `rtabort!`, and `rtunwrap!`.

## Integration Points
The safe wrapper module calls these functions for SGX file, socket, allocation, threading, event, and time operations. This file is the direct bridge to the external enclave runner ABI.

## Risks
Every generated raw function is unsafe because ABI argument correctness is external to Rust's type system. Signature drift between Rust macro declarations and the enclave ABI would corrupt register interpretation. Pointer/integer casts are especially sensitive under provenance rules.

## Test and Build Signals
There are no direct tests in this file. Build success depends on the SGX ABI macro expansion and the external `usercall` symbol being supplied by the target runtime.
