# Research: sources/meson/test cases/failing/120 subproject sandbox violation/subprojects/subproj1/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `120 subproject sandbox violation` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 63 bytes, content hash `df7506ce5a`. Representative lines: `project('subproj1')` | `install_data('file.txt')` | `subdir('nested')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `install_data`, `subdir`. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:nested`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
