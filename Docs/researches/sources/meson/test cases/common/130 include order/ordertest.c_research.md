# Research: sources/meson/test cases/common/130 include order/ordertest.c

## Purpose
C/header fixture source for `sources/meson/test cases/common/130 include order`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 200 bytes. Parent fixture/directory: `sources/meson/test cases/common/130 include order`.

## Important APIs/Data Structures
- Functions: `main`.
- Includes: `hdr.h`, `prefer-build-dir-over-src-dir.h`.

## Control Flow
- Executable entry point runs a narrow assertion/return-code check for the fixture.
- Success is communicated through a zero process exit or zero-valued helper return.
- Preprocessor checks intentionally fail when include paths, defines, or compiler options are wrong.

## Dependencies
- Header dependencies: `hdr.h`, `prefer-build-dir-over-src-dir.h`.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/130 include order` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Include path order or generated header availability can change compile results.
- Return-code semantics must remain aligned with parent test expectations.

## Test/Build Signals
- Runtime executable exit status is the primary test signal.
- Compile/link success under the parent project test is a required signal.
