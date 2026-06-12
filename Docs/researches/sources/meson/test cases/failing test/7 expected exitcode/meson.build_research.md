# Research: sources/meson/test cases/failing test/7 expected exitcode/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `7 expected exitcode` in the `failing test` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 8 lines, 388 bytes, content hash `39045a140a`. Representative lines: `project('expected exitcode', 'c')` | `passing_exe = executable('passing', 'main.c', c_args: ['-DEXIT_CODE=0'])` | `gnu_error_exe = executable('failing', 'main.c', c_args: ['-DEXIT_CODE=99'])`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `executable`, `test`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
