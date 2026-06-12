# Research: sources/meson/test cases/csharp/2 library/meson.build

## Purpose
- This file defines Meson build logic for Meson test case `2 library` in the `csharp` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 16 lines, 450 bytes, content hash `ca6fd12023`. Representative lines: `project('C# library', 'cs')` | `python3 = import('python3').find_python()` | `generated_sources = custom_target('gen_sources',`.

## Important APIs/Data Structures
- Meson DSL calls observed include `project`, `import`, `custom_target`, `shared_library`, `executable`, `test`. Target/declaration APIs in this file include `executable`, `shared_library`, `custom_target`, `test`.

## Control Flow
- Meson evaluates this file during configuration, executes conditionals/loops immediately, records target graph objects, and defers compiler, generator, install, and test actions to the backend build or test runner as declared.

## Dependencies
- Declared or structural dependencies visible here: None visible in this file.

## Integration Points
- Integrates with Meson by contributing project metadata, target declarations, configured/generated files, subdirectories, subprojects, test registrations, or install rules from this test fixture.

## Risks
- Custom target command/output lists must stay aligned with Meson dependency tracking.
- Install path assertions are platform- and prefix-sensitive.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Registers test or benchmark invocations consumed by `meson test`.
