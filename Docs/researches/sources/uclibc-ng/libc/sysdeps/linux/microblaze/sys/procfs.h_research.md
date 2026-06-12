# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/sys/procfs.h

## Purpose

This header defines microblaze ELF core-dump and `/proc` register/status types used by debuggers and libc consumers.

## Important APIs and Data Structures

Macros: `_SYS_PROCFS_H`, `ELF_GREG_T`, `ELF_NGREG`, `ELF_GREGSET_T`, `ELF_FPREGSET_T`, `ELF_PRARGSZ.; typedefs: elf_greg_t`, `elf_gregset_t`, `elf_fpregset_t`, `prgregset_t`, `prfpregset_t`, `lwpid_t`, `prstatus_t`, `prpsinfo_t.; structs: elf_gregset`, `elf_siginfo`, `elf_prstatus`, `timeval`, `elf_prpsinfo`.; function declarations: none declared

## Control Flow

There is no executable control flow. The preprocessor gates direct inclusion, pulls in system type headers, and exposes fixed register-set and process-status layouts to C users.

## Dependencies

It depends on `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, `<sys/user.h>`, and the architecture's kernel/user register layout.

## Integration Points

It integrates with `<sys/procfs.h>`, ELF core note generation/parsing, GDB/libthread_db-style users, and any code reading `elf_prstatus` or `elf_prpsinfo`.

## Risks

The risk is ABI mismatch with kernel core-file notes. Register counts, field widths, and padding must remain compatible with the architecture kernel and debugger expectations.

## Test/Build Signals

Build signals are successful inclusion through public `<sys/procfs.h> and compile tests that instantiate elf_gregset_t`, `prstatus_t`, `and prpsinfo_t`. Runtime validation comes from debugger/core-file inspection.
