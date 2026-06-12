# Research: sources/meson/test cases/failing/121 override and add_project_dependency/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `121 override and add_project_dependency` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 9 lines, 239 bytes, content hash `71fbb48b55`. Representative lines: `project('super', 'c')` | `inc = include_directories('inc')` | `lib = static_library('sneaky', 'lib.c', include_directories: inc)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `include_directories`, `static_library`, `declare_dependency`, `subproject`. Target/declaration APIs in this file include `static_library`, `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `sneaky`, `subproject:a`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
