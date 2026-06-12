# Research: sources/meson/test cases/common/273 both libraries/test.json

## Purpose
- This file declares test harness metadata for Meson test case `273 both libraries` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 21 lines, 486 bytes, content hash `9d07863ec0`. Representative lines: `{` | `"matrix": {` | `"options": {`.

## Important APIs/Data Structures
- Harness metadata keys include `matrix`, `matrix.options`, `matrix.options.default_library`, `matrix.options.default_library.[].val`, `matrix.options.default_both_libraries`, `matrix.options.default_both_libraries.[].val`, `matrix.options.use_dep`, `matrix.options.use_dep.[].val`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `matrix`, `options`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
