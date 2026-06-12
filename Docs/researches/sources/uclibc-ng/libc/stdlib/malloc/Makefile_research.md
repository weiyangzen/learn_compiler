# Research: sources/uclibc-ng/libc/stdlib/malloc/Makefile

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/Makefile` is the directory makefile entry point for the compact malloc implementation.

## Important APIs and Data Structures

Important build APIs are the included common make rules and delegation to `Makefile.in` for object selection.

## Control Flow

Make reads this file, imports shared rules, and lets `Makefile.in` add allocator objects to libc variables.

## Dependencies

It depends on the uClibc make infrastructure and the local `Makefile.in`.

## Integration Points

It integrates `libc/stdlib/malloc` into the stdlib allocator build.

## Risks

Risks are include-order or variable initialization changes that skip the allocator directory.

## Test and Build Signals

Signals are successful make traversal into `libc/stdlib/malloc` and clean target availability.
