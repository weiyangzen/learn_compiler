# Research: sources/meson/test cases/common/98 subproject subdir/subprojects/sub_novar/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `98 subproject subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 181 bytes, content hash `ec357f1a44`. Representative lines: `project('sub-novar', 'c', version : '1.0')` | `meson.override_dependency('sub-novar', declare_dependency())` | `meson.override_dependency('sub-notfound', dependency('', required : false))`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `declare_dependency`, `dependency`. Target/declaration APIs in this file include `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `sub-novar`, `sub-notfound`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
