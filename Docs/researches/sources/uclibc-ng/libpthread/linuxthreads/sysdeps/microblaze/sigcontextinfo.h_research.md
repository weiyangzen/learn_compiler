# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/microblaze/sigcontextinfo.h

## Purpose
Defines MicroBlaze-specific signal-handler context macros used by LinuxThreads signal wrappers.

## Important APIs/Data Structures
Defines `SIGCONTEXT` as `struct sigcontext *` and `SIGCONTEXT_EXTRA_ARGS` as empty.

## Control Flow
There is no runtime flow. The macros shape the function signature and argument forwarding for old-style signal handlers in `signals.c`.

## Dependencies
Depends on the platform exposing `struct sigcontext` through signal-related headers included by users.

## Integration Points
`signals.c` includes `<bits/sigcontextinfo.h>` and uses these macros in `pthread_sighandler` and user-handler dispatch.

## Risks
If the kernel/libc signal ABI changes, the wrapper will call user handlers with the wrong context signature.

## Test/Build Signals
Compile MicroBlaze signal handling and run user `sigaction`, `sigwait`, and signal-handler longjmp tests.
