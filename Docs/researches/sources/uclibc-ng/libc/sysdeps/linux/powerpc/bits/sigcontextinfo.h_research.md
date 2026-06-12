# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/bits/sigcontextinfo.h

## Purpose
Exposes architecture process-debugging ABI definitions consumed by ptrace, core files, signal frames, or debugger-facing register descriptions. This file is a powerpc debug abi component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, `CALL_SIGHANDLER. Direct includes: signal.h. Named structs/unions/enums: sigcontext`.

## Control Flow
There is little runtime control flow; consumers include the header and interpret kernel-supplied register arrays, ptrace request codes, or signal context pointers using these layouts.

## Dependencies
This file depends on direct includes listed above. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by public headers, core dump tooling, ptrace clients, signal handlers, and debugger integrations expecting Linux-compatible layouts.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
