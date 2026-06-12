# Research: sources/meson/test cases/cmake/17 include path order/subprojects/cmMod/incG/cmMod.hpp

## Purpose
C++ fixture source for `sources/meson/test cases/cmake/17 include path order/subprojects/cmMod/incG`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 203 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/17 include path order/subprojects/cmMod/incG`.

## Important APIs/Data Structures
- Types/classes/structs: `CMMODLIB___EXPORT`.
- Includes: `cmmodlib++_export.h`, `string`.

## Control Flow
- Header content is consumed by sibling sources or include-order tests rather than executed directly.

## Dependencies
- Header dependencies: `cmmodlib++_export.h`, `string`.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/cmake/17 include path order/subprojects/cmMod/incG` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Include path order or generated header availability can change compile results.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
