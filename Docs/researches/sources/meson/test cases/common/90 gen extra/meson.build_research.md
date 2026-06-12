# Research: sources/meson/test cases/common/90 gen extra/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `90 gen extra` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 41 lines, 1149 bytes, content hash `1838b35594`. Representative lines: `project('extra args in gen', 'c')` | `prog = find_program('srcgen.py')` | `gen = generator(prog,`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `find_program`, `generator`, `test`, `executable`. Target/declaration APIs in this file include `executable`, `generator`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Generated-source ordering and placeholder expansion are the main hazards.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
