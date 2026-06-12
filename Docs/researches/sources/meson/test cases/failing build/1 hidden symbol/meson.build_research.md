# Research: sources/meson/test cases/failing build/1 hidden symbol/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `1 hidden symbol` in the `failing build` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 12 lines, 310 bytes, content hash `df939e4821`. Representative lines: `project('hidden symbol', 'c')` | `if host_machine.system() == 'windows' or host_machine.system() == 'cygwin'` | `error('MESON_SKIP_TEST -fvisibility=hidden does not work for PE files.')`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `error`, `shared_library`, `executable`. Target/declaration APIs in this file include `executable`, `shared_library`.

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
