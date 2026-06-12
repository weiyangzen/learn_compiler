# Research: sources/meson/test cases/common/81 extract all/three.c

## Purpose
- This file provides C test code for Meson test case `81 extract all` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 6 lines, 57 bytes, content hash `45514030a1`. Representative lines: `int func3(void) {` | `return 3;` | `}`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `func3`. macros None visible in this file. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: None visible in this file.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Return expressions such as `3`. act as runtime pass/fail signals when linked into a test executable.
