# Research: sources/meson/test cases/common/121 object only target/source2.def

## Purpose
assembly/IR fixture source for `sources/meson/test cases/common/121 object only target`. It supplies a small compile/link/runtime behavior checked by Meson project tests.

Source size: 29 bytes. Parent fixture/directory: `sources/meson/test cases/common/121 object only target`.

## Important APIs/Data Structures
- No exported API beyond being compiled, included, linked, or installed by the surrounding build fixture.

## Control Flow
- The surrounding build file compiles or includes this file; behavior is observed through compile/link success or simple runtime return values.

## Dependencies
- Local headers and the compiler/linker selected by the parent Meson or CMake fixture.

## Integration Points
- Referenced by build definitions in `sources/meson/test cases/common/121 object only target` or a nearby parent directory.
- Participates in Meson project-test compile, link, generated-source, include-order, or runtime checks.

## Risks
- Fixture source is intentionally small, so accidental edits can remove the specific behavior under test.

## Test/Build Signals
- Compile/link success under the parent project test is a required signal.
