# Research: sources/rust/library/std/src/sys/pal/sgx/abi/reloc.rs

## Purpose
Applies SGX enclave ELF relative relocations at runtime.

## Important APIs/Data Structures
`R_X86_64_RELATIVE` is the only accepted relocation type. Packed `Rela<T>` mirrors ELF RELA entries. `relocate_elf_rela` reads post-linker symbols `RELA` and `RELACOUNT`.

## Control Flow
If there are no relocations, it returns. Otherwise it builds a slice of RELA entries from an image-relative pointer, validates each relocation type, and writes image-relative addend pointers into image-relative relocation offsets.

## Dependencies
Depends on `mem::rel_ptr`, `mem::rel_ptr_mut`, `slice::from_raw_parts`, and post-linker relocation metadata from `entry.S`.

## Integration Points
Called once by `tcs_init` in `abi/mod.rs` before regular Rust code runs in the enclave.

## Risks
Only relative relocations are allowed; any other relocation aborts. The packed RELA layout and post-linker metadata must match the generated binary. This runs before full relocation, so dependencies must remain minimal and relocation-safe.

## Test/Build Signals
SGX startup tests should verify relocated global/static access. Malformed relocation tables should abort. Builds validate symbol names and x86-64 layout assumptions.
