# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/sys/procfs.h

## Purpose
Defines bfin public `<sys/procfs.h>` ABI structures and constants exposed to applications, debuggers, core-file readers, or low-level libc callers.

## Important APIs / Data Structures
Data structures: `anonymous struct`, `elf_siginfo`, `elf_prstatus`, `timeval`, `elf_prpsinfo. Key macros/constants: _SYS_PROCFS_H`, `ELF_NGREG`, `ELF_PRARGSZ`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `features.h`, `sys/time.h`, `sys/types.h`, `sys/user.h`.

## Integration Points
Included directly by applications and libc internals that need public system ABI declarations; layout must match kernel/user ABI expectations for this architecture.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
