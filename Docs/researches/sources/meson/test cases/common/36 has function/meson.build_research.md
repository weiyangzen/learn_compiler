# Research: sources/meson/test cases/common/36 has function/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `36 has function` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 116 lines, 5249 bytes, content hash `63fa501779`. Representative lines: `project('has function', 'c', 'cpp')` | `host_system = host_machine.system()` | `unit_test_args = '-I/tmp'`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `error`, `found`, `assert`, `library`, `message`. Target/declaration APIs in this file include `library`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Because this is a compact regression fixture, small edits can accidentally remove the exact behavior the case is meant to cover.

## Test/Build Signals
- Configuration-time assertions/errors are explicit pass/fail signals.
