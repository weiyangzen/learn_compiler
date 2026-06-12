# Research: sources/meson/test cases/common/120 extract all shared library/three.c

## Purpose
C/header fixture source for `sources/meson/test cases/common/120 extract all shared library`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 57 bytes. Parent fixture/directory: `sources/meson/test cases/common/120 extract all shared library`.

## Important APIs/Data Structures
- Functions: `func3`.

## Control Flow
- The surrounding build file compiles or includes this file; behavior is observed through compile/link success or simple runtime return values.

## Dependencies
- Local headers and the compiler/linker selected by the parent Meson or CMake fixture.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/120 extract all shared library` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Fixture source is intentionally small, so accidental edits can remove the specific behavior under test.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
