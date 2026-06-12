# Research: sources/valgrind/memcheck/tests/resvn_stack.c

## Purpose

`resvn_stack.c` tests stack reservation/growth handling when a large stack frame is reserved but only the high end is accessed. It checks that fresh stack bytes are handled deterministically by Memcheck.

## Important APIs and Data Structures

The file defines noinline `big`, which declares `volatile char c[200000]`, reads `c[200000 - 1]`, and prints one of two messages. `main` only calls `big`.

## Control Flow

`main` enters `big`; `big` reserves a large stack array, accesses only its last byte, and prints either `Accessing fresh stack` or `Accessing fresh stack` through two differently structured format strings.

## Dependencies

It depends on `stdio` and compiler support for the noinline attribute. The observed behavior depends on target stack growth and Memcheck's stack addressability model.

## Integration Points

The integration point is Memcheck's stack extension/reservation logic, especially avoiding premature mapping or undefined-output instability when only part of a large frame is touched.

## Risks

Compiler optimization could change the stack allocation or read pattern if `volatile` or noinline is removed. Stack size limits on unusual environments could affect execution.

## Test and Build Signals

Expected stderr is deterministic text indicating fresh stack access, with no uninitialized-value report caused by the deliberately uninitialized volatile byte controlling which equivalent string is printed.
