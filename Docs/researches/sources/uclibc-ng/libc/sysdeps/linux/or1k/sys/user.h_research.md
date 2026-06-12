# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/sys/user.h

## Purpose
Exposes architecture process-debugging ABI definitions consumed by ptrace, core files, signal frames, or debugger-facing register descriptions. This header is intentionally thin on some architectures and mostly exists to satisfy applications that include the historical Linux `<sys/user.h>` interface.

## Important APIs/Data Structures
Detected preprocessor definitions: `_SYS_USER_H`. Named structs/unions/enums: `user`.

## Control Flow
There is little runtime control flow; consumers include the header and interpret kernel-supplied register arrays, ptrace request codes, or signal context pointers using these layouts.

## Dependencies
This file depends on feature-test and architecture configuration macros, Linux syscall number headers. Within the restricted source set, the closest peer dependencies are files from the same `or1k` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by public headers, core dump tooling, ptrace clients, signal handlers, and debugger integrations expecting Linux-compatible layouts.

## Risks
OR1K risks center on exact kernel/user ABI parity for register numbers, SPR bit definitions, and signal/core-file layouts; drift breaks debuggers and low-level context manipulation. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an or1k uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
