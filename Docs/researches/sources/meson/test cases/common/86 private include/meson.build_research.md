# Research: sources/meson/test cases/common/86 private include/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `86 private include` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 63 bytes, content hash `01f10f83a1`. Representative lines: `project('access private', 'c')` | `subdir('stlib')` | `subdir('user')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `subdir`. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:stlib`, `subdir:user`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
