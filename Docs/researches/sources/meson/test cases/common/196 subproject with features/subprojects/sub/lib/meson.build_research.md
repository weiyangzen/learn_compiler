# Research: sources/meson/test cases/common/196 subproject with features/subprojects/sub/lib/meson.build

## Purpose
This Meson build definition participates in the `196 subproject with features` regression case for subproject with features. It declares or composes build targets, tests, generated files, dependencies, or subdirectories that exercise Meson behavior rather than production library behavior.

## Important APIs/Data Structures
Important Meson APIs are `declare_dependency`, `include_directories`, `static_library`. Declared target/test entries include `static_library:sub`. Dependency names are none visible; subdirectories are none visible; subprojects are none visible; discovered programs are none visible; queried options are none visible.

## Control Flow
Meson evaluates this file during setup, resolves variables and helper objects, descends into subdirectories or subprojects when requested, and registers targets/tests for the backend. Build-time control then moves to generated custom commands, compilers, linkers, or test executables named here.

## Dependencies
Primary dependencies are Meson DSL functions plus any local source files in the case directory. Neighbor files in this scoped case include `meson.build`, `meson_options.txt`, `nothing.c`, `subprojects/auto_sub_with_missing_dep/meson.build`, `subprojects/disabled_sub/lib/meson.build`, `subprojects/disabled_sub/lib/sub.c`, `subprojects/disabled_sub/lib/sub.h`, `subprojects/disabled_sub/meson.build`, `subprojects/sub/lib/sub.c`, `subprojects/sub/lib/sub.h`, `subprojects/sub/meson.build`.

## Integration Points
The file is the integration point between the source fixture and Meson backend generation: it translates local C/C++/Python/JSON fixtures into targets, generated outputs, install checks, dependency checks, or edge-case configuration assertions.

## Risks
Changes can alter configure-time behavior, backend target names, dependency resolution, quoting, install metadata, or expected failure modes. Because these are regression fixtures, even simplifying a target can remove coverage for a Meson edge case.

## Test/Build Signals
Useful signals are successful `meson setup` for positive cases, expected configure failure for negative cases, target graph generation without name/path collisions, and passing `meson test` or install/introspection checks when the case defines them.
