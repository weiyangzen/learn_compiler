# Research: sources/meson/test cases/failing/112 run_target in add_install_script/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `112 run_target in add_install_script` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 8 lines, 206 bytes, content hash `0c7129f01f`. Representative lines: `project('trivial test', 'c')` | `python = find_program('python3')` | `exe = executable('trivialprog', 'trivial.c')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `find_program`, `executable`, `run_target`. Target/declaration APIs in this file include `executable`, `run_target`.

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
