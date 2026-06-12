# Research: sources/meson/test cases/failing/119 pkgconfig not relocatable outside prefix/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `119 pkgconfig not relocatable outside prefix` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 23 lines, 490 bytes, content hash `f3229f906f`. Representative lines: `project(` | `'pkgconfig-not-relocatable-outside-prefix',` | `version : '1.0',`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `import`. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Pkg-config metadata is sensitive to install paths, dependency exposure, and native/cross environment differences.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
