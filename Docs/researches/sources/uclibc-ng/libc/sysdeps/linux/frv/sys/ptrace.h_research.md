# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/sys/ptrace.h

## Purpose
Defines frv ptrace request/register interfaces used by debuggers and process-control code. The source is 139 lines / 4725 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `__ptrace_request`.
- Important macros/constants: `_SYS_PTRACE_H = 1`, `PT_TRACE_ME = PTRACE_TRACEME`, `PT_READ_I = PTRACE_PEEKTEXT`, `PT_READ_D = PTRACE_PEEKDATA`, `PT_READ_U = PTRACE_PEEKUSER`, `PT_WRITE_I = PTRACE_POKETEXT`, `PT_WRITE_D = PTRACE_POKEDATA`, `PT_WRITE_U = PTRACE_POKEUSER`, `PT_CONTINUE = PTRACE_CONT`, `PT_KILL = PTRACE_KILL`, `PT_STEP = PTRACE_SINGLESTEP`, `PT_GETREGS = PTRACE_GETREGS`, `PT_SETREGS = PTRACE_SETREGS`, `PT_GETFPREGS = PTRACE_GETFPREGS`, `PT_SETFPREGS = PTRACE_SETFPREGS`, `PT_ATTACH = PTRACE_ATTACH`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<features.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Installed as an architecture-specific public sys/ header for applications and libc internals that need kernel-visible register or context layouts.
- Also integrates with FR-V FDPIC dynamic-loader relocation and program-header iteration support.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
