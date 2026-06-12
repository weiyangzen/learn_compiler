# Research: sources/meson/test cases/common/273 both libraries/src/library.c

## Purpose
- This file provides C test code for Meson test case `273 both libraries` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 13 lines, 190 bytes, content hash `86bb688cdc`. Representative lines: `int library_function(void)` | `{` | `int sum = both_libraries_function();`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `library_function`. macros None visible in this file. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: `library.h`, `both_libraries.h`.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Return expressions such as `sum + 1`, `sum`. act as runtime pass/fail signals when linked into a test executable.
