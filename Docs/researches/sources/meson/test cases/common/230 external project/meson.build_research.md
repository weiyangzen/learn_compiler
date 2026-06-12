# Research: sources/meson/test cases/common/230 external project/meson.build

## Purpose
This Meson build definition participates in the `230 external project` regression case for external project. It declares or composes build targets, tests, generated files, dependencies, or subdirectories that exercise Meson behavior rather than production library behavior.

## Important APIs/Data Structures
Important Meson APIs are `error`, `executable`, `find_program`, `import`, `library`, `project`, `subdir`. Declared target/test entries include `executable:test-find-library`, `library:somelib`. Dependency names are none visible; subdirectories are `libfoo`; subprojects are none visible; discovered programs are `pkg-config`, `make`; queried options are none visible.

## Control Flow
Meson evaluates this file during setup, resolves variables and helper objects, descends into subdirectories or subprojects when requested, and registers targets/tests for the backend. Build-time control then moves to generated custom commands, compilers, linkers, or test executables named here.

## Dependencies
Primary dependencies are Meson DSL functions plus any local source files in the case directory. Neighbor files in this scoped case include `app.c`, `func.c`, `func.h`, `libfoo/configure`, `libfoo/libfoo.c`, `libfoo/libfoo.h`, `libfoo/meson.build`, `test.json`.

## Integration Points
The file is the integration point between the source fixture and Meson backend generation: it translates local C/C++/Python/JSON fixtures into targets, generated outputs, install checks, dependency checks, or edge-case configuration assertions.

## Risks
Changes can alter configure-time behavior, backend target names, dependency resolution, quoting, install metadata, or expected failure modes. Because these are regression fixtures, even simplifying a target can remove coverage for a Meson edge case.

## Test/Build Signals
Useful signals are successful `meson setup` for positive cases, expected configure failure for negative cases, target graph generation without name/path collisions, and passing `meson test` or install/introspection checks when the case defines them.
