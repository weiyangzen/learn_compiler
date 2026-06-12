# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/__syscall_error.c

## Purpose

This file provides the MicroBlaze hidden C helper used by syscall wrappers when the kernel returns an error value.

## Important APIs and Data Structures

The sole API is `long __syscall_error(int err_no) attribute_hidden`. It calls `__set_errno(-err_no)` and returns `-1`, matching wrappers that pass a negative kernel errno.

## Control Flow

Control flow is intentionally linear: receive the raw negative errno, store its positive value in thread/global `errno`, and return the libc failure sentinel.

## Dependencies

It depends on `<errno.h>`, `<features.h>`, `and uClibc's __set_errno` macro/function, plus assembly wrappers that branch to it with the kernel return still available.

## Integration Points

MicroBlaze `PSEUDO wrappers`, `clone.S`, and related syscall glue integrate with this helper for standard libc errno semantics.

## Risks

The sign convention is architecture-specific here. Passing an already-positive errno would store a negative `errno`, while changing wrappers without this file would break all syscall failures.

## Test/Build Signals

Build signals are link resolution for hidden `__syscall_error`. Runtime signals include invalid syscall arguments returning `-1` and setting positive `errno` such as `EINVAL`.
