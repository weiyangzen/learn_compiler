# Research: sources/meson/test cases/d/2 static library/test.json

## Purpose
- This file declares test harness metadata for Meson test case `2 static library` in the `d` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 8 lines, 185 bytes, content hash `70e105bfb9`. Representative lines: `{` | `"installed": [` | `{"type": "exe", "file": "usr/bin/app_s"},`.

## Important APIs/Data Structures
- Harness metadata keys include `installed`, `installed.[].type`, `installed.[].file`, `installed.[].language`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `installed`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
