# Research: sources/meson/test cases/common/112 subdir subproject/prog/prog.c

## Purpose
C/header fixture source for `sources/meson/test cases/common/112 subdir subproject/prog`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 55 bytes. Parent fixture/directory: `sources/meson/test cases/common/112 subdir subproject/prog`.

## Important APIs/Data Structures
- Functions: `main`.
- Includes: `sub.h`.

## Control Flow
- Executable entry point runs a narrow assertion/return-code check for the fixture.

## Dependencies
- Header dependencies: `sub.h`.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/112 subdir subproject/prog` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Include path order or generated header availability can change compile results.
- Return-code semantics must remain aligned with parent test expectations.

## Test/Build Signals
- Runtime executable exit status is the primary test signal.
- Compile/link success under the parent project test is a required signal.
