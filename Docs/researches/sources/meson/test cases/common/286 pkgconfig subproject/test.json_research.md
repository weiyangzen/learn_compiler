# Research: sources/meson/test cases/common/286 pkgconfig subproject/test.json

## Purpose
- This file declares test harness metadata for Meson test case `286 pkgconfig subproject` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 16 lines, 370 bytes, content hash `e943937a2d`. Representative lines: `{` | `"installed": [` | `{ "type": "file", "file": "usr/lib/pkgconfig/simple.pc"},`.

## Important APIs/Data Structures
- Harness metadata keys include `installed`, `installed.[].type`, `installed.[].file`, `matrix`, `matrix.options`, `matrix.options.default_library`, `matrix.options.default_library.[].val`. Top-level JSON type is `dict`.

## Control Flow
- No executable control flow exists in the JSON file; the Meson test harness interprets the metadata to parameterize setup, expected output, install checks, skips, or platform-specific behavior.

## Dependencies
- Data dependencies are encoded as metadata fields rather than imports: `matrix`, `installed`, `options`.

## Integration Points
- The surrounding Meson test runner consumes this file beside the fixture to alter how the case is configured, built, tested, or validated.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- Pkg-config metadata is sensitive to install paths, dependency exposure, and native/cross environment differences.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Presence of this file is itself a test harness signal for special expectations beyond default configure/build/test behavior.
