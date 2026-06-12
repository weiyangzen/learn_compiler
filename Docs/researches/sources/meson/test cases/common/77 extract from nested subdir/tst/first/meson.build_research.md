# Research: sources/meson/test cases/common/77 extract from nested subdir/tst/first/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `77 extract from nested subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 136 bytes, content hash `e9c3416890`. Representative lines: `first_exe = executable('first_exe', 'exe_first.c',` | `objects : first_lib.extract_objects('lib_first.c'))` | `test('first_test', first_exe)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `executable`, `test`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
