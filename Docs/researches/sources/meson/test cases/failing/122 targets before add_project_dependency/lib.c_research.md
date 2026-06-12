# Research: sources/meson/test cases/failing/122 targets before add_project_dependency/lib.c

## Purpose
- This file provides C test code for Meson test case `122 targets before add_project_dependency` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 4 lines, 62 bytes, content hash `a71dc8f26c`. Representative lines: `void f() {puts("hello");}`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `f`. macros None visible in this file. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: `stdio.h`, `lib.h`.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
