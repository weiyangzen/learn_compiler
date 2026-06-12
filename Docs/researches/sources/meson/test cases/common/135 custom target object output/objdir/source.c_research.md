# Research: sources/meson/test cases/common/135 custom target object output/objdir/source.c

## Purpose
C/header fixture source for `sources/meson/test cases/common/135 custom target object output/objdir`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 41 bytes. Parent fixture/directory: `sources/meson/test cases/common/135 custom target object output/objdir`.

## Important APIs/Data Structures
- Functions: `func1_in_obj`.

## Control Flow
- Success is communicated through a zero process exit or zero-valued helper return.

## Dependencies
- Local headers and the compiler/linker selected by the parent Meson or CMake fixture.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/135 custom target object output/objdir` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Fixture source is intentionally small, so accidental edits can remove the specific behavior under test.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
