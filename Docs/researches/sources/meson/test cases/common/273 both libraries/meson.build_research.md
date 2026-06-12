# Research: sources/meson/test cases/common/273 both libraries/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `273 both libraries` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 143 lines, 3346 bytes, content hash `98d25a97cf`. Representative lines: `project(` | `'test both libraries',` | `'c',`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `both_libraries`, `files`, `declare_dependency`, `get_option`, `library`, `executable`, `test`. Target/declaration APIs in this file include `executable`, `library`, `both_libraries`, `test`, `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
