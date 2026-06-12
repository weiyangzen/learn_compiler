# Research: sources/newlib-cygwin/libgloss/microblaze/crt4.S

## Purpose
MicroBlaze startup for Xilkernel ELF process images.

## Important APIs/Data Structures
Exports `_start` and `_exit`; `_exit` calls `elf_process_exit`.

## Control Flow
Sets anchors/stack, calls `_crtinit`, then `exit`. Low-level `_exit` delegates process termination to Xilkernel's `elf_process_exit`.

## Dependencies
Depends on `_crtinit`, `exit`, `elf_process_exit`, and linker symbols.

## Integration Points
Used for MicroBlaze applications running as Xilkernel ELF processes.

## Risks
Requires Xilkernel runtime symbol availability. Not suitable for bare standalone images without `elf_process_exit`.

## Test/Build Signals
Xilkernel process exit should return through `elf_process_exit` instead of trapping or branching to zero.
