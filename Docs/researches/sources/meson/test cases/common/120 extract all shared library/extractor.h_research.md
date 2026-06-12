# Research: sources/meson/test cases/common/120 extract all shared library/extractor.h

## Purpose
C/header fixture source for `sources/meson/test cases/common/120 extract all shared library`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 82 bytes. Parent fixture/directory: `sources/meson/test cases/common/120 extract all shared library`.

## Important APIs/Data Structures
- Functions: `func1`, `func2`, `func3`, `func4`.

## Control Flow
- Header content is consumed by sibling sources or include-order tests rather than executed directly.

## Dependencies
- Local headers and the compiler/linker selected by the parent Meson or CMake fixture.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/120 extract all shared library` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Fixture source is intentionally small, so accidental edits can remove the specific behavior under test.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
