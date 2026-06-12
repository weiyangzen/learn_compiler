# Research: sources/meson/test cases/common/98 subproject subdir/subprojects/sub/lib/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `98 subproject subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 4 lines, 173 bytes, content hash `f9a76e3c0b`. Representative lines: `lib = static_library('sub', 'sub.c')` | `libSub = declare_dependency(include_directories: include_directories('.'), link_with: lib)` | `meson.override_dependency('sub-1.0', libSub)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `static_library`, `declare_dependency`, `include_directories`. Target/declaration APIs in this file include `static_library`, `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `sub-1.0`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
