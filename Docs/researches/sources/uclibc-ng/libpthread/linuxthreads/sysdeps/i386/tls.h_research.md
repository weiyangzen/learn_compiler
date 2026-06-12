# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/i386/tls.h

## Purpose
Defines i386 TLS control-block layout and setup macros for LinuxThreads when floating stacks and TLS support are enabled.

## Important APIs/Data Structures
Defines `dtv_t`, `tcbhead_t`, TCB size/alignment macros, `TLS_TCB_AT_TP`, `INSTALL_DTV`, `INSTALL_NEW_DTV`, `GET_DTV`, `TLS_DO_MODIFY_LDT`, `TLS_DO_SET_THREAD_AREA`, `TLS_SETUP_GS_SEGMENT`, `TLS_INIT_TP`, and `THREAD_DTV`.

## Control Flow
TLS initialization builds a user descriptor for `%gs`, tries `set_thread_area` when configured, falls back to `modify_ldt` where needed, installs DTV pointers, and sets the thread pointer.

## Dependencies
Depends on `<pt-machine.h>`, `<stdbool.h>`, `<stddef.h>`, `<stdint.h>`, `<sysdep.h>`, and `<linuxthreads/descr.h>`. Uses kernel syscalls `set_thread_area`/`modify_ldt` through inline assembly.

## Integration Points
`pthread.c` and manager stack setup consume `TLS_INIT_TP` and descriptor layout macros. Dynamic linker/TLS code uses DTV access macros.

## Risks
This file is gated by feature macros and even leaves `USE_TLS` commented in the inspected source. `%gs` setup, PIC `%ebx` handling, and syscall fallback ordering are high-risk for early startup.

## Test/Build Signals
Build i386 with TLS support, run TLS variable access in multiple pthreads, create/destroy many threads, and test old-kernel fallback paths if supported.
