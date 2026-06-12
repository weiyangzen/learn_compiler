# Research: sources/meson/test cases/common/98 subproject subdir/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `98 subproject subdir` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 111 lines, 4665 bytes, content hash `98cea3a320`. Representative lines: `project('proj', 'c')` | `subproject('sub')` | `libSub = dependency('sub', fallback: ['sub', 'libSub'])`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `subproject`, `dependency`, `executable`, `test`, `assert`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `sub`, `sub-1.0`, `new-dep`, `sub2`, `sub-novar`, `sub-notfound`, `sub_implicit`, `sub_implicit_provide1`, `sub_implicit_provide2`, `glib-2.0`, `gobject-2.0`, `subsub`, plus 5 more.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
- Configuration-time assertions/errors are explicit pass/fail signals.
