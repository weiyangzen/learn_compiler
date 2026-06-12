# Research: sources/meson/test cases/common/58 multiple generators/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `58 multiple generators` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 14 lines, 383 bytes, content hash `e77c814ad1`. Representative lines: `project('trickier generator', 'cpp')` | `comp = find_program('mygen.py')` | `subdir('subdir')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `find_program`, `subdir`, `custom_target`, `executable`, `include_directories`, `test`. Target/declaration APIs in this file include `executable`, `custom_target`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:subdir`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Generated-source ordering and placeholder expansion are the main hazards.
- Custom target command/output lists must stay aligned with Meson dependency tracking.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
