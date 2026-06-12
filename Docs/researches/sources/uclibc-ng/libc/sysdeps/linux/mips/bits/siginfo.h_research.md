# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/siginfo.h

## Purpose

This header defines mips signal ABI constants, structures, or helper macros used by uClibc signal handling.

## Important APIs and Data Structures

Macros: `__have_sigval_t`, `__have_siginfo_t`, `__SI_MAX_SIZE`, `__SI_PAD_SIZE`, `si_pid`, `si_uid`, `si_timerid`, `si_overrun`, `si_status`, `si_utime`, `si_stime`, `si_value`, `si_int`, `si_ptr`, `si_addr`, `si_addr_lsb`, `si_band`, `si_fd; additional symbols are present in the file.; typedefs: none declared; structs: __pthread_attr_s`.; function declarations: none declared

## Control Flow

There is no standalone flow. The preprocessor exposes signal numbers, `sigaction` layouts, sigcontext fields, signal-stack records, or frame structures used by C and assembly signal code.

## Dependencies

It depends on Linux signal UAPI values, architecture register layouts, and uClibc feature macros.

## Integration Points

It integrates public signal APIs, `sigaction.c`, debugger context helpers, and kernel signal-frame compatibility.

## Risks

Signal ABI drift is severe: wrong numbers, masks, or frame layouts can break handler delivery, signal return, and debugger unwinding.

## Test/Build Signals

Build signals are signal wrapper compilation and public header inclusion. Runtime signals include installing handlers, SA_SIGINFO context inspection, alternate stacks, and signal return.
