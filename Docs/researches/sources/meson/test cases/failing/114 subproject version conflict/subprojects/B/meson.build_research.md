# Research: sources/meson/test cases/failing/114 subproject version conflict/subprojects/B/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `114 subproject version conflict` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 4 lines, 59 bytes, content hash `413b2e279b`. Representative lines: `project('B', version: '100')` | `B_dep = declare_dependency()`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `declare_dependency`. Target/declaration APIs in this file include `declare_dependency`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
