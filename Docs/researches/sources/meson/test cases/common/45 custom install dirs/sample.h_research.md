# Research: sources/meson/test cases/common/45 custom install dirs/sample.h

## Purpose
- This file declares C/C++ interfaces or fixture data for Meson test case `45 custom install dirs` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 7 lines, 60 bytes, content hash `365824c0df`. Representative lines: `int wackiness();`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `wackiness`. macros `SAMPLE_H`. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: None visible in this file.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Successful inclusion is itself a build signal for header visibility and dependency propagation.
