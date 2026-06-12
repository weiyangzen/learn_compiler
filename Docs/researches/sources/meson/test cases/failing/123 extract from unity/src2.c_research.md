# Research: sources/meson/test cases/failing/123 extract from unity/src2.c

## Purpose
- This file provides C test code for Meson test case `123 extract from unity` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 4 lines, 43 bytes, content hash `fe90649e5c`. Representative lines: `int sub_lib_method2() {` | `return 1337;` | `}`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `sub_lib_method2`. macros None visible in this file. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: None visible in this file.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Unity builds can expose duplicate symbol, include-order, and static-scope assumptions.

## Test/Build Signals
- Return expressions such as `1337`. act as runtime pass/fail signals when linked into a test executable.
