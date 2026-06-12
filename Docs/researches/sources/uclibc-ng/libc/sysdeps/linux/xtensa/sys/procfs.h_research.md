# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/sys/procfs.h

## Purpose

Defines Xtensa ELF core/procfs register and process-status structures.

## Important APIs/Data Structures

Provides `ELF_NGREG`, `ELF_NFPREG`, `ELF_PRARGSZ`, general/floating register set typedefs, `struct elf_siginfo`, `struct elf_prstatus`, and `struct elf_prpsinfo`.

## Control Flow

No runtime flow exists; ptrace/core-dump tooling compiles these layouts into consumers.

## Dependencies

Depends on `<features.h>`, `<sys/time.h>`, `<sys/types.h>`, and `<sys/user.h>`.

## Integration Points

Integrated with `<sys/procfs.h>`, debuggers, core file readers, and ELF note generation/inspection.

## Risks

Register counts and field widths must match kernel core dump ABI or tools misread process state.

## Test/Build Signals

Signals are header compile tests and debugger/core-file compatibility checks on Xtensa.
