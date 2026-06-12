# Research: sources/meson/test cases/failing build/3 cmake subproject isolation/test.json

## Purpose
- This file declares test harness metadata for Meson test case `3 cmake subproject isolation` in the `failing build` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 6 lines, 51 bytes, content hash `622a835c87`. Representative lines: `{` | `"tools": {` | `"cmake": ">=3.14"`.

## Important APIs/Data Structures
- Harness metadata keys include `tools`, `tools.cmake`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `tools`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
