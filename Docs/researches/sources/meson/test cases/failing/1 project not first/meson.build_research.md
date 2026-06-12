# Research: sources/meson/test cases/failing/1 project not first/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `1 project not first` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 113 bytes, content hash `9477125733`. Representative lines: `var = 'assignment before project() call'` | `project('no worky', 'c')` | `test('not run', executable('prog', 'prog.c'))`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `test`, `executable`. Target/declaration APIs in this file include `executable`, `test`.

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
