# Research: sources/meson/test cases/failing/133 rust link_language/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `133 rust link_language` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 11 lines, 270 bytes, content hash `76db45270e`. Representative lines: `project('rust wrong link language', 'c')` | `if not add_languages('rust', required: false)` | `error('MESON_SKIP_TEST test requires rust compiler')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `add_languages`, `error`, `executable`. Target/declaration APIs in this file include `executable`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Configuration-time assertions/errors are explicit pass/fail signals.
