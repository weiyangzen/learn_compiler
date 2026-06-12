# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/bits/stackinfo.h

## Purpose

This header declares the microblaze stack growth direction for generic uClibc stack and unwind logic.

## Important APIs and Data Structures

Macros: `_STACKINFO_H`, `_STACK_GROWS_DOWN`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no runtime control flow; consumers use the macro at compile time to choose address comparisons and stack-bound calculations.

## Dependencies

It depends only on architecture ABI knowledge and include ordering through generic stack helpers.

## Integration Points

It integrates with pthread stack checks, alloca/stack metadata, and jump-buffer unwind predicates.

## Risks

A wrong growth-direction macro reverses stack range tests and can break cancellation, guard checks, or unwinding.

## Test/Build Signals

Build signals are successful inclusion by generic stack code. Runtime signals are stack-bound and cancellation tests on the architecture.
