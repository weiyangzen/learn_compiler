# Research: sources/meson/test cases/common/291 subproject with foreign lang/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `291 subproject with foreign lang` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 14 lines, 326 bytes, content hash `d515343c6c`. Representative lines: `project('depfallback', 'cpp')` | `subp = subproject('pcre2')` | `lib = static_library('intlib', 'intlib.cpp',`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `subproject`, `static_library`, `executable`. Target/declaration APIs in this file include `executable`, `static_library`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subproject:pcre2`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
