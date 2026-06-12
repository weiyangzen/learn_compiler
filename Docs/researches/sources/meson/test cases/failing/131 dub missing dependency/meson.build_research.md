# Research: sources/meson/test cases/failing/131 dub missing dependency/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `131 dub missing dependency` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 18 lines, 458 bytes, content hash `2154e25f51`. Representative lines: `project('Dub dependency not in dub.json')` | `if not add_languages('d', required: false)` | `error('MESON_SKIP_TEST test requires D compiler')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `add_languages`, `error`, `find_program`, `dependency`. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `urld`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Configuration-time assertions/errors are explicit pass/fail signals.
