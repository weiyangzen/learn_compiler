# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/Makefile.arch

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/Makefile.arch` participates in the uClibc-ng build for the arm Linux sysdeps directory. It selects architecture-specific sources, install headers, and conditional objects needed to build libc for that target.

## Important APIs/Data Structures

- Make variables assigned here include `libc-nonshared-$(UCLIBC_HAS_THREADS_NATIVE)`, `libc-static-$(UCLIBC_HAS_THREADS_NATIVE)`, `CSRC-$(UCLIBC_HAS_CONTEXT_FUNCS)`, `SSRC-$(UCLIBC_HAS_CONTEXT_FUNCS)`, `CC_IS_EABI_CHECK`, `CSRC-$(IS_EABI)`, `SSRC-$(IS_EABI)`, `CSRC-$(UCLIBC_HAS_WCHAR)`, `libc-static-$(IS_EABI)`, `libc-nonshared-$(IS_EABI)`.
- Make targets/rules include `CSRC-y`, `SSRC-y`, `ARCH_OBJ_FILTEROUT-$(IS_EABI)`.

## Control Flow

The make fragment is evaluated by the surrounding uClibc build. Variable assignments add architecture objects and headers, conditional clauses include or exclude objects for configuration features, and pattern rules feed the selected sources into the common libc build pipeline.

## Dependencies

This file depends on the top-level uClibc make variables, Kconfig feature symbols, and common sysdeps build rules.

## Integration Points

It is consumed by the uClibc build system when `TARGET_ARCH` selects arm, contributing object lists, install headers, and architecture-specific compiler/assembler inputs to libc and startup object builds.

## Risks

- Build-list mistakes silently omit architecture objects or install the wrong headers, producing link failures or ABI mismatches only for this target.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Build signals are the selected object lists and generated install headers for feature combinations such as threads, shared libc, FDPIC, or architecture-specific syscall support.
