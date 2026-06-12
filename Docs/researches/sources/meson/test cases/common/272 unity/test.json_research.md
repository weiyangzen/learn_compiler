# Research: sources/meson/test cases/common/272 unity/test.json

## Purpose
- This file declares test harness metadata for Meson test case `272 unity` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 6 lines, 85 bytes, content hash `7f5c990cb4`. Representative lines: `{` | `"installed": [` | `{"type": "file", "file": "usr/lib/libslib_installed.a"}`.

## Important APIs/Data Structures
- Harness metadata keys include `installed`, `installed.[].type`, `installed.[].file`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `installed`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Install path assertions are platform- and prefix-sensitive.
- Unity builds can expose duplicate symbol, include-order, and static-scope assumptions.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
