# Research: sources/meson/test cases/failing/119 pkgconfig not relocatable outside prefix/test.json

## Purpose
- This file declares test harness metadata for Meson test case `119 pkgconfig not relocatable outside prefix` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 9 lines, 309 bytes, content hash `f2614a49f1`. Representative lines: `{` | `"stdout": [` | `{`.

## Important APIs/Data Structures
- Harness metadata keys include `stdout`, `stdout.[].line`, `stdout.[].match`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `stdout`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Pkg-config metadata is sensitive to install paths, dependency exposure, and native/cross environment differences.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
