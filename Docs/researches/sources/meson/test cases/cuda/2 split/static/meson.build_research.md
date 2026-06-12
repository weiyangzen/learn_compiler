# Research: sources/meson/test cases/cuda/2 split/static/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `2 split` in the `cuda` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 130 bytes, content hash `7fe41faa3b`. Representative lines: `l = static_library('clib', 'lib.cu')` | `exe = executable('staexe', 'main_static.cpp',` | `link_with : l)`.

## Important APIs/Data Structures
- Meson DSL calls observed include `static_library`, `executable`, `test`. Target/declaration APIs in this file include `executable`, `static_library`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- CUDA tests depend on compiler/toolkit availability and host compiler compatibility.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
