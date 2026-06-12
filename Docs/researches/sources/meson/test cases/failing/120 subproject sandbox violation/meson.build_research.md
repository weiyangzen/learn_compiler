# Research: sources/meson/test cases/failing/120 subproject sandbox violation/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `120 subproject sandbox violation` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 35 lines, 899 bytes, content hash `a858be390b`. Representative lines: `project('subproject-sandbox-violation')` | `sub1_d = subproject('subproj1').get_variable('d')` | `sub1_mustfail = sub1_d.get_variable('dir') / '..' / 'file.txt'`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `subproject`, `declare_dependency`, `get_option`, `custom_target`. Target/declaration APIs in this file include `custom_target`, `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subproject:subproj1`, `subproject:subproj2`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Custom target command/output lists must stay aligned with Meson dependency tracking.
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
