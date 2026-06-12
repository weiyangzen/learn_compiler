# Research: sources/meson/test cases/failing/134 invalid build_subdir/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `134 invalid build_subdir` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 25 lines, 828 bytes, content hash `9900f03291`. Representative lines: `project('invalid build_subdir test', 'c', meson_version : '>= 1.9.1')` | `conf = configuration_data()` | `conf.set('var', 'mystring')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `configuration_data`, `configure_file`, `files`, `run_target`. Target/declaration APIs in this file include `run_target`, `configure_file`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
