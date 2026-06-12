# Research: sources/meson/test cases/failing/124 generator host binary/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `124 generator host binary` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 15 lines, 393 bytes, content hash `80cc27c9fa`. Representative lines: `project('generator host binary no exe_wrapper')` | `if meson.can_run_host_binaries()` | `error('MESON_SKIP_TEST: test requires that build machine cannot run host binaries')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `error`, `add_languages`, `executable`, `generator`, `library`. Target/declaration APIs in this file include `executable`, `library`, `generator`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Generated-source ordering and placeholder expansion are the main hazards.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Configuration-time assertions/errors are explicit pass/fail signals.
