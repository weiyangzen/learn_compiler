# Research: sources/meson/test cases/common/273 both libraries/src/main.c

## Purpose
- This file provides C test code for Meson test case `273 both libraries` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 9 lines, 112 bytes, content hash `30fc505176`. Representative lines: `int main(void)` | `{` | `int sum = library_function();`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `main`. macros None visible in this file. and types None visible in this file.

## Control Flow
- Compiled control flow is intentionally small: exported helper functions return fixed values or call related fixture functions; `main` functions validate linkage/runtime assumptions and use return codes as assertions.

## Dependencies
- Includes/imports visible in this file: `library.h`.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Return expressions such as `sum == EXPECTED ? 0 : 1`. act as runtime pass/fail signals when linked into a test executable.
