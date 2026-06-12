# Research: sources/rust/library/std/src/sys/pal/sgx/abi/mod.rs

## Purpose
Assembles the SGX ABI runtime, including entry assembly, relocation, TLS setup, thread entry, panic output, and usercalls.

## Important APIs/Data Structures
Exports modules `panic`, `mem`, `thread`, `tls`, and `usercalls`; keeps `reloc` private. Defines `EntryReturn(u64, u64)`, `tcs_init`, `entry`, `exit_with_code`, and `abort_reentry`.

## Control Flow
On first TCS entry, `tcs_init` uses a three-state atomic spin lock to ensure ELF RELA relocations run once before secondary TCS execution. `entry` allocates a TLS block with the system allocator, activates it, then either enters a secondary thread or calls external `main` and exits. `exit_with_code` writes a debug panic message for nonzero exits and performs a usercall exit.

## Dependencies
Depends on `entry.S`, relocation code, TLS module, SGX thread module, usercall exit, `System` allocator, atomics, and runtime assertion/abort macros.

## Integration Points
This file is the Rust side of the assembly entry contract. It initializes relocation and TLS before ordinary Rust code runs in the enclave.

## Risks
`tcs_init` runs before relocation, so indirect symbol access can fail. Secondary TCS entry before main relocation aborts. Library-mode support is noted as incomplete. TLS allocation uses the system allocator to avoid global allocator TLS dependence.

## Test/Build Signals
SGX executable builds validate global assembly inclusion and no-mangle symbols. Runtime signals include relocation-once behavior, secondary thread entry, TLS destructor cleanup, main argument passing, and exit usercall behavior.
