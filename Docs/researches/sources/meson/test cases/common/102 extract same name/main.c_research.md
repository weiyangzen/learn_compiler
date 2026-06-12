# Research: sources/meson/test cases/common/102 extract same name/main.c

## Purpose
C/header fixture source for `sources/meson/test cases/common/102 extract same name`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 100 bytes. Parent fixture/directory: `sources/meson/test cases/common/102 extract same name`.

## Important APIs/Data Structures
- Functions: `func1`, `func2`, `main`.

## Control Flow
- Executable entry point runs a narrow assertion/return-code check for the fixture.

## Dependencies
- Local headers and the compiler/linker selected by the parent Meson or CMake fixture.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/102 extract same name` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Return-code semantics must remain aligned with parent test expectations.

## Test/Build Signals
- Runtime executable exit status is the primary test signal.
- Compile/link success under the parent project test is a required signal.
