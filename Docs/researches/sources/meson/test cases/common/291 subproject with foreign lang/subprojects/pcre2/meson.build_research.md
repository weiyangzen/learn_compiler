# Research: sources/meson/test cases/common/291 subproject with foreign lang/subprojects/pcre2/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `291 subproject with foreign lang` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 4 lines, 69 bytes, content hash `2fa7a2d781`. Representative lines: `project('pcre2', 'c')` | `pcre2_lib = shared_library('pcre2', 'pcre.c')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `shared_library`. Target/declaration APIs in this file include `shared_library`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
