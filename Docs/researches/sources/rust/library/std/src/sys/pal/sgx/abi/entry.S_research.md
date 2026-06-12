# Research: sources/rust/library/std/src/sys/pal/sgx/abi/entry.S

## Purpose
Defines the Fortanix SGX enclave assembly entry, exit, usercall, thread-local storage accessors, and post-linker metadata symbols.

## Important APIs/Data Structures
Exports `IMAGE_BASE`, post-linker global variables such as heap, relocation, enclave size, debug, text, and unwind metadata, plus functions `elf_entry`, `sgx_entry`, `usercall`, `get_tcs_addr`, `get_tls_ptr`, `set_tls_ptr`, and `take_debug_panic_buf_ptr`. TCS local storage offsets define saved user and enclave state.

## Control Flow
`elf_entry` prints an error if the enclave binary is run as a normal Linux executable. `sgx_entry` saves user state, initializes debug panic buffer state, clears CPU extended state, handles first-entry TCS initialization, calls Rust `entry`, and exits via `EEXIT`. `usercall` saves enclave state, clears registers/state, exits to userspace, and restores on reentry. Accessor functions read/write GS-relative TCS local fields.

## Dependencies
Depends on SGX `ENCLU` semantics, x86-64 ABI, GS-based TCS local storage layout, Rust functions `tcs_init`, `entry`, and `abort_reentry`, and post-linker-filled symbols.

## Integration Points
Included by `abi/mod.rs` through `global_asm!`. Rust SGX memory, TLS, panic, usercall, relocation, and threading code rely on the exported symbols and storage layout.

## Risks
Register clearing and state restoration are security-sensitive. Offsets must match the loader/TCS layout and Rust extern declarations. Changes to exported globvars require linker version-script updates. Reentry after abort routes to `abort_reentry`, and debug mode state saving alters panic diagnostics.

## Test/Build Signals
SGX target assembly and link tests validate symbols. Runtime enclave tests should cover main entry, secondary TCS entry, usercall return, abort path, TLS pointer access, debug panic buffer capture, and execution as a non-enclave binary.
