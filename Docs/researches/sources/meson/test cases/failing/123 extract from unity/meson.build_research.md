# Research: sources/meson/test cases/failing/123 extract from unity/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `123 extract from unity` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 180 bytes, content hash `abfd6f9bf5`. Representative lines: `project('extract nonexisting gen', 'c')` | `lib1 = library('lib1', 'src1.c', 'src2.c', override_options: ['unity=on'])` | `lib2 = library('lib2', objects: lib1.extract_objects('src1.c'))`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `library`. Target/declaration APIs in this file include `library`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Unity builds can expose duplicate symbol, include-order, and static-scope assumptions.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
