# Research: sources/meson/test cases/common/98 subproject subdir/subprojects/sub_static/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `98 subproject subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 10 lines, 461 bytes, content hash `091df4bc72`. Representative lines: `project('sub_static')` | `assert(get_option('default_library') == 'static')` | `assert(get_option('bar') == true)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `assert`, `get_option`, `declare_dependency`. Target/declaration APIs in this file include `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `sub_static`, `sub_static2`, `sub_static3`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.

## Test/Build Signals
- Configuration-time assertions/errors are explicit pass/fail signals.
