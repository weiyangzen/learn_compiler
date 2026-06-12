# Research: sources/meson/test cases/common/79 same basename/lib.c

## Purpose
- This file provides C test code for Meson test case `79 same basename` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 23 lines, 451 bytes, content hash `9e57048cb6`. Representative lines: `int DLL_PUBLIC func(void) {` | `return 1;` | `}`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `func`. macros `DLL_PUBLIC`. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: None visible in this file.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Return expressions such as `1`, `0`. act as runtime pass/fail signals when linked into a test executable.
