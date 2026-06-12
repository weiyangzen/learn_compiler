# Research: sources/meson/test cases/common/277 generator custom_tgt subdir/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `277 generator custom_tgt subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 25 lines, 452 bytes, content hash `cb7b221f59`. Representative lines: `project('276 generator custom_tgt subdir')` | `python = find_program('python3', required: true)` | `args = [`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `find_program`, `subdir`, `generator`, `custom_target`. Target/declaration APIs in this file include `custom_target`, `generator`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:include`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Generated-source ordering and placeholder expansion are the main hazards.
- Custom target command/output lists must stay aligned with Meson dependency tracking.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
