# Research: sources/meson/test cases/failing/128 utf8 with bom subdir/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `128 utf8 with bom subdir` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 4 lines, 50 bytes, content hash `dc6a394660`. Representative lines: `project('utf8 with bom subdir')` | `subdir('subdir')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `subdir`. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:subdir`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
