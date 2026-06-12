# Research: sources/meson/test cases/failing/118 cmake subproject error/test.json

## Purpose
- This file declares test harness metadata for Meson test case `118 cmake subproject error` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 11 lines, 249 bytes, content hash `1abef01623`. Representative lines: `{` | `"stdout": [` | `{`.

## Important APIs/Data Structures
- Harness metadata keys include `stdout`, `stdout.[].line`, `tools`, `tools.cmake`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `stdout`, `tools`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
