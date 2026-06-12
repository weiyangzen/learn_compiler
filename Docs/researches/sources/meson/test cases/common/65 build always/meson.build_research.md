# Research: sources/meson/test cases/common/65 build always/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `65 build always` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 15 lines, 304 bytes, content hash `a19c8b1034`. Representative lines: `project('run always', 'c')` | `version = '1.0.0'` | `vgen = find_program('version_gen.py')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `find_program`, `custom_target`, `executable`. Target/declaration APIs in this file include `executable`, `custom_target`.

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
