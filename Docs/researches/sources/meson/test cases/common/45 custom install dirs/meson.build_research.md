# Research: sources/meson/test cases/common/45 custom install dirs/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `45 custom install dirs` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 12 lines, 704 bytes, content hash `4d2d3711bc`. Representative lines: `project('custom install dirs', 'c')` | `executable('prog', 'prog.c', install : true, install_dir : 'dib/dab/dub')` | `executable('prog2', 'prog.c', install : true, install_dir : get_option('prefix') + '/dib/dab/dub2')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `executable`, `get_option`, `install_headers`, `install_data`, `install_subdir`. Target/declaration APIs in this file include `executable`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:subdir`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
