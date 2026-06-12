# Research: sources/meson/test cases/common/150 reserved targets/meson.build

## Purpose
This Meson build definition participates in the `150 reserved targets` regression case for reserved targets. It declares or composes build targets, tests, generated files, dependencies, or subdirectories that exercise Meson behavior rather than production library behavior.

## Important APIs/Data Structures
Important Meson APIs are `custom_target`, `import`, `project`, `subdir`. Declared target/test entries include `custom_target:ctlist-test`. Dependency names are none visible; subdirectories are `all`, `benchmark`, `clean`, `clean-ctlist`, `clean-gcda`, `clean-gcno`, `coverage`, `coverage-html`, `coverage-text`, `coverage-xml`, `dist`, `distcheck`, `... (19 total)`; subprojects are none visible; discovered programs are none visible; queried options are none visible.

## Control Flow
Meson evaluates this file during setup, resolves variables and helper objects, descends into subdirectories or subprojects when requested, and registers targets/tests for the backend. Build-time control then moves to generated custom commands, compilers, linkers, or test executables named here.

## Dependencies
Primary dependencies are Meson DSL functions plus any local source files in the case directory. Neighbor files in this scoped case include `all/meson.build`, `benchmark/meson.build`, `clean/meson.build`, `clean-ctlist/meson.build`, `clean-gcda/meson.build`, `clean-gcno/meson.build`, `coverage/meson.build`, `coverage-html/meson.build`, `coverage-sonarqube/meson.build`, `coverage-text/meson.build`, `coverage-xml/meson.build`, `dist/meson.build`, `... (22 total)`.

## Integration Points
The file is the integration point between the source fixture and Meson backend generation: it translates local C/C++/Python/JSON fixtures into targets, generated outputs, install checks, dependency checks, or edge-case configuration assertions.

## Risks
Changes can alter configure-time behavior, backend target names, dependency resolution, quoting, install metadata, or expected failure modes. Because these are regression fixtures, even simplifying a target can remove coverage for a Meson edge case.

## Test/Build Signals
Useful signals are successful `meson setup` for positive cases, expected configure failure for negative cases, target graph generation without name/path collisions, and passing `meson test` or install/introspection checks when the case defines them.
