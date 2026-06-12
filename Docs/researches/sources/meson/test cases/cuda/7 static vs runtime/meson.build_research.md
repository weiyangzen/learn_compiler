# Research: sources/meson/test cases/cuda/7 static vs runtime/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `7 static vs runtime` in the `cuda` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 152 bytes, content hash `3798e8f7e7`. Representative lines: `project('static msvc runtime', 'cuda', version : '1.0.0', default_options : ['b_vscrt=mtd'])` | `exe = executable('prog', 'main.cu')` | `test('cudatest', exe)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `executable`, `test`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- CUDA tests depend on compiler/toolkit availability and host compiler compatibility.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
