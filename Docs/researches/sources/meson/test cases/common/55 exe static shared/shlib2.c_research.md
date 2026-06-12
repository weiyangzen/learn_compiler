# Research: sources/meson/test cases/common/55 exe static shared/shlib2.c

## Purpose
- This file provides C test code for Meson test case `55 exe static shared` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 9 lines, 156 bytes, content hash `00655a9794`. Representative lines: `int statlibfunc(void);` | `int statlibfunc2(void);` | `int DLL_PUBLIC shlibfunc2(void) {`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `shlibfunc2`. macros None visible in this file. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: `subdir/exports.h`.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Return expressions such as `statlibfunc() - statlibfunc2()`. act as runtime pass/fail signals when linked into a test executable.
