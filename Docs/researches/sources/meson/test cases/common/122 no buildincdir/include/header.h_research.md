# Research: sources/meson/test cases/common/122 no buildincdir/include/header.h

## Purpose
C/header fixture source for `sources/meson/test cases/common/122 no buildincdir/include`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 32 bytes. Parent fixture/directory: `sources/meson/test cases/common/122 no buildincdir/include`.

## Important APIs/Data Structures
- Functions: `foobar`.

## Control Flow
- Header content is consumed by sibling sources or include-order tests rather than executed directly.

## Dependencies
- Local headers and the compiler/linker selected by the parent Meson or CMake fixture.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/122 no buildincdir/include` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Fixture source is intentionally small, so accidental edits can remove the specific behavior under test.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
