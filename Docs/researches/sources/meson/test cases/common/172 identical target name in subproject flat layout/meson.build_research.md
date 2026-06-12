# Research: sources/meson/test cases/common/172 identical target name in subproject flat layout/meson.build

## Purpose
This Meson build definition participates in the `172 identical target name in subproject flat layout` regression case for identical target name in subproject flat layout. It declares or composes build targets, tests, generated files, dependencies, or subdirectories that exercise Meson behavior rather than production library behavior.

## Important APIs/Data Structures
Important Meson APIs are `error`, `executable`, `project`, `static_library`, `subproject`, `test`. Declared target/test entries include `executable:prog`, `static_library:foo`, `test:main test`. Dependency names are none visible; subdirectories are none visible; subprojects are `subproj`; discovered programs are none visible; queried options are none visible.

## Control Flow
Meson evaluates this file during setup, resolves variables and helper objects, descends into subdirectories or subprojects when requested, and registers targets/tests for the backend. Build-time control then moves to generated custom commands, compilers, linkers, or test executables named here.

## Dependencies
Primary dependencies are Meson DSL functions plus any local source files in the case directory. Neighbor files in this scoped case include `foo.c`, `main.c`, `subprojects/subproj/foo.c`, `subprojects/subproj/meson.build`.

## Integration Points
The file is the integration point between the source fixture and Meson backend generation: it translates local C/C++/Python/JSON fixtures into targets, generated outputs, install checks, dependency checks, or edge-case configuration assertions.

## Risks
Changes can alter configure-time behavior, backend target names, dependency resolution, quoting, install metadata, or expected failure modes. Because these are regression fixtures, even simplifying a target can remove coverage for a Meson edge case.

## Test/Build Signals
Useful signals are successful `meson setup` for positive cases, expected configure failure for negative cases, target graph generation without name/path collisions, and passing `meson test` or install/introspection checks when the case defines them.
