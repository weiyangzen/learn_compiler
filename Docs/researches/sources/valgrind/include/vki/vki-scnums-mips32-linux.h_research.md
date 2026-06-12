# Research: sources/valgrind/include/vki/vki-scnums-mips32-linux.h

## Purpose

`vki-scnums-mips32-linux.h` defines Linux MIPS o32 syscall numbers for Valgrind. MIPS o32 uses a syscall base offset of 4000, so this header expresses each `__NR_*` value as `__NR_Linux + offset` and exposes the architecture-specific numbering expected by the MIPS32 Linux kernel ABI.

## Important APIs/Data Structures

- `__NR_Linux` is defined as `4000`, documenting the o32 syscall range.
- `__NR_*` macros cover legacy syscalls, IPC/socket multiplexing slots, 64-bit file/time variants, modern `openat`-family syscalls, `statx`, `rseq`, time64 calls, io_uring, pidfd, Landlock, futex2-style calls, mount APIs, LSM attribute calls, `mseal`, and file attribute calls.
- `__NR_Linux_syscalls`, `__NR_O32_Linux`, and `__NR_O32_Linux_syscalls` summarize the o32 table range as seen by Valgrind.

## Control Flow

The file is a straight include-guarded macro table. There is no runtime logic and no ABI branching inside the file; every definition is for the MIPS32 o32 ABI. Code that includes the header receives constants in kernel table order and can use them in switch statements or wrapper-table initializers.

## Dependencies

The values are derived from `linux/arch/mips/include/uapi/asm/unistd.h`. The header does not include other files directly, but it depends on the surrounding build selecting it only for MIPS32 Linux and on Valgrind's syscall wrapper declarations matching these names.

## Integration Points

The MIPS32 Linux syscall dispatcher uses these constants to map guest syscall numbers to Valgrind wrapper implementations. The explicit o32 base integrates with generic Valgrind code that expects full syscall numbers rather than raw table offsets. Definitions for new shared Linux syscalls must stay aligned with wrapper support in Linux generic or MIPS-specific syscall handling.

## Risks

The o32 base offset is a common source of off-by-base errors. `__NR_Linux_syscalls` and `__NR_O32_Linux_syscalls` can become stale because newer high-numbered syscalls are appended beyond the historical count. Time64 and old 32-bit time syscalls coexist, so wrapper code must select the correct structure layouts. MIPS o32 argument passing can differ from other 32-bit Linux ABIs, making correct numbering necessary but not sufficient.

## Test/Build Signals

Build signals include successful MIPS32 Linux target compilation and no duplicate or missing `__NR_*` references in syscall wrappers. Runtime signals include correct handling of basic o32 programs, `mmap`/`mmap2`, `socketcall` or direct socket syscalls as applicable, time64 syscalls, and modern syscalls such as `openat2`, `clone3`, and `futex_waitv` when tests exercise them.
