# Research: sources/meson/test cases/common/95 manygen/subdir/funcinfo.def

## Purpose
- This file supplies export-symbol metadata for Meson test case `95 manygen` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 2 lines, 9 bytes, content hash `eab1a0c2d8`. Representative lines: `gen_func`.

## Important APIs/Data Structures
- Data tokens visible in the fixture include `gen_func`.

## Control Flow
- There is no runtime control flow; consumers read this as static input, export metadata, template text, or generated-source seed data.

## Dependencies
- Dependencies are implicit in whichever listed Meson/Python/C helper reads this file inside the same fixture.

## Integration Points
- The file integrates as fixture input for generation, install, parser, lexer, pkg-config/export, or content-check behavior.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Stable file content and paths are the build/test signals; changes can alter generated outputs or install assertions.
