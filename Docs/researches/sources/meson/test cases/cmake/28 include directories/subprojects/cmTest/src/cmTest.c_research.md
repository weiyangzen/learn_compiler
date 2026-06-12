# Research: sources/meson/test cases/cmake/28 include directories/subprojects/cmTest/src/cmTest.c

## Purpose
C/header fixture source for `sources/meson/test cases/cmake/28 include directories/subprojects/cmTest/src`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 98 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/28 include directories/subprojects/cmTest/src`.

## Important APIs/Data Structures
- Functions: `cmTestFunc`.
- Includes: `include/cmTest.h`, `stdio.h`.

## Control Flow
- The surrounding build file compiles or includes this file; behavior is observed through compile/link success or simple runtime return values.

## Dependencies
- Header dependencies: `include/cmTest.h`, `stdio.h`.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/cmake/28 include directories/subprojects/cmTest/src` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Include path order or generated header availability can change compile results.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
