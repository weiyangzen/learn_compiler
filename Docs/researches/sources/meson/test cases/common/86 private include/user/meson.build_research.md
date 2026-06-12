# Research: sources/meson/test cases/common/86 private include/user/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `86 private include` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 6 lines, 121 bytes, content hash `92111dc526`. Representative lines: `exe = executable('libuser', 'libuser.c',` | `link_with : stlib,` | `include_directories : st_priv_inc)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `executable`, `test`. Target/declaration APIs in this file include `executable`, `test`.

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
