# Research: sources/meson/test cases/common/279 expected exitcode/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `279 expected exitcode` in the `common` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 10 lines, 395 bytes, content hash `a30b055323`. Representative lines: `project('expected exitcode', 'c')` | `foreach num : [0,1,5,77,99,255]` | `define = '-DEXIT_CODE=' + num.to_string()`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `executable`, `test`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
