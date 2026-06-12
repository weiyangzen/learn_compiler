# Research: sources/meson/test cases/cuda/12 cuda dependency (mixed)/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `12 cuda dependency (mixed)` in the `cuda` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 205 bytes, content hash `37eb323374`. Representative lines: `project('cuda dependency', 'cpp', 'cuda')` | `exe = executable('prog', 'prog.cpp', 'kernel.cu', dependencies: dependency('cuda', modules: ['cublas', 'nvidia-ml']), link_language: 'cpp')` | `test('cudatest', exe)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `executable`, `dependency`, `test`. Target/declaration APIs in this file include `executable`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: `cuda`.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- CUDA tests depend on compiler/toolkit availability and host compiler compatibility.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
