# Research: sources/meson/test cases/cuda/2 split/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `2 split` in the `cuda` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 7 lines, 121 bytes, content hash `c08608239a`. Representative lines: `project('simple', 'cuda', 'cpp')` | `exe = executable('prog', 'main.cpp', 'lib.cu')` | `test('cudatest', exe)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `executable`, `test`, `subdir`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `subdir:static`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- CUDA tests depend on compiler/toolkit availability and host compiler compatibility.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
