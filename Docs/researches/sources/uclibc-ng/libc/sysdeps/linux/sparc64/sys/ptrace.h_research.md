# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/sys/ptrace.h

## Purpose

`sys/ptrace.h` defines SPARC64 ptrace request enums, option bits, event codes, and peeksiginfo structures.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_PTRACE_H`, `PT_TRACE_ME`, `PT_READ_I`, `PT_READ_D`, `PT_READ_U`, `PT_WRITE_I`, `PT_WRITE_D`, `PT_WRITE_U`, `PT_CONTINUE`, `PT_KILL`, `PT_STEP`, `PT_DETACH`, `PTRACE_SUNDETACH`, `PT_ATTACH`, `PTRACE_WRITEDATA`, `PTRACE_READTEXT`, `PTRACE_READDATA`, `PTRACE_WRITETEXT`, `and 15 more`, `types or tagged layouts __ptrace_request`, `__ptrace_setoptions`, `__ptrace_eventcodes`, `__ptrace_peeksiginfo_args`, `__ptrace_peeksiginfo_flags`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are features.h`, `bits/types.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the ptrace request constants, option flags, event IDs, and syscall tracing helpers visible to libc internals or applications; notable gates are `_SYS_PTRACE_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the SPARC64 Linux ABI, compiler preprocessing, and local include inputs `features.h`, `bits/types.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng SPARC64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Ptrace constants are consumed by debuggers and tracers. Wrong numeric values can perform a different operation on a traced process, which is a serious debugging and safety risk.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
