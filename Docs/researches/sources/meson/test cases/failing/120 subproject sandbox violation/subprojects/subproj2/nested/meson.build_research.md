# Research: sources/meson/test cases/failing/120 subproject sandbox violation/subprojects/subproj2/nested/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `120 subproject sandbox violation` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 0 lines, 0 bytes, content hash `da39a3ee5e`. No non-comment source lines were present.

## Important APIs/Data Structures
- Meson DSL calls observed include None visible in this file. Target/declaration APIs in this file include None visible in this file.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Empty content may be intentional fixture data; adding text would change semantics.

## Test/Build Signals
- Successful Meson configure/build/test execution for this fixture is the primary validation signal.
