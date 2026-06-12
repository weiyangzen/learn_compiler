# Research: sources/meson/test cases/common/130 include order/sub4/main.h

## Purpose
C/header fixture source for `sources/meson/test cases/common/130 include order/sub4`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 32 bytes. Parent fixture/directory: `sources/meson/test cases/common/130 include order/sub4`.

## Important APIs/Data Structures
- Includes: `some.h`.

## Control Flow
- Header content is consumed by sibling sources or include-order tests rather than executed directly.

## Dependencies
- Header dependencies: `some.h`.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/130 include order/sub4` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Include path order or generated header availability can change compile results.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
