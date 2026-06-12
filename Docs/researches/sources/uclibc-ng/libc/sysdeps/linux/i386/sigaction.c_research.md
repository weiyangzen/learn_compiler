# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sigaction.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sigaction.c` implements i386 `sigaction`, including restorer trampolines for the kernel signal-return ABI. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `__libc_sigaction. Important macros include SA_RESTORER`, `RESTORE(name`, `syscall)`, `RESTORE2(name`, `syscall). Important structures include sigaction`, `old_kernel_sigaction. Extern declarations include extern void restore_rt(void) __asm__ ("__restore_rt") attribute_hidden`, `extern void restore(void) __asm__ ("__restore") attribute_hidden. Build variables and targets include kact.sa_handler = act->sa_handler;`, `kact.sa_flags = act->sa_flags;`, `kact.sa_restorer = (act->sa_flags & SA_SIGINFO) ? &restore_rt : &restore;`, `act = &kact;`, `kact.k_sa_handler = act->sa_handler;`, `kact.sa_mask = act->sa_mask.__val[0];`, `kact.sa_flags = act->sa_flags | SA_RESTORER;`, `kact.sa_restorer = &restore;. Visibility and alias directives include strong_alias(__libc_sigaction,sigaction)`, `libc_hidden_def(sigaction)`, `weak_alias(__libc_sigaction,sigaction)`, `libc_hidden_weak(sigaction)`.

## Control Flow

The wrapper copies user `struct sigaction` data into the kernel layout, installs the correct restorer trampoline, invokes the signal-action syscall path, copies old action data back when requested, and exposes aliases for public `sigaction`.

## Dependencies

Direct dependencies visible in the file are `#include <errno.h>`, `#include <signal.h>`, `#include <string.h>`, `#include <sys/syscall.h>`, `#include <bits/kernel_sigaction.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It builds into the architecture libc object set selected by `Makefile.arch` and is reached through the corresponding public libc API, hidden libc alias, or low-level syscall wrapper.

## Risks

The main risks are architecture ABI mismatch, assembler portability issues, and hidden/public alias mistakes that change the exported libc surface.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; building representative libc and application code that uses the exported API.
