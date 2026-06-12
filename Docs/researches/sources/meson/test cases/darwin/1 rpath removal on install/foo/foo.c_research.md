# Research: sources/meson/test cases/darwin/1 rpath removal on install/foo/foo.c

## Purpose
- This file provides C test code for Meson test case `1 rpath removal on install` in the `darwin` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 3 lines, 29 bytes, content hash `3ec85919ff`. Representative lines: `int foo() {` | `return 1 + 2;` | `}`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `foo`. macros None visible in this file. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: None visible in this file.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Install path assertions are platform- and prefix-sensitive.
- RPATH behavior is platform-specific and especially sensitive on Darwin.

## Test/Build Signals
- Return expressions such as `1 + 2`. act as runtime pass/fail signals when linked into a test executable.
