# Research: sources/meson/test cases/common/71 ctarget dependency/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `71 ctarget dependency` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 26 lines, 660 bytes, content hash `91cde091e7`. Representative lines: `project('custom target dependency')` | `g1 = find_program('gen1.py')` | `g2 = find_program('gen2.py')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `find_program`, `custom_target`. Target/declaration APIs in this file include `custom_target`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Custom target command/output lists must stay aligned with Meson dependency tracking.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
