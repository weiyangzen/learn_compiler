# Research: sources/meson/test cases/common/77 extract from nested subdir/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `77 extract from nested subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 9 lines, 162 bytes, content hash `1a91b90071`. Representative lines: `project('Extract objects from subdirs', 'c')` | `if meson.is_unity()` | `message('Unity build: skipping incompatible test')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `message`, `subdir`. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:src`, `subdir:tst`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Unity builds can expose duplicate symbol, include-order, and static-scope assumptions.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
