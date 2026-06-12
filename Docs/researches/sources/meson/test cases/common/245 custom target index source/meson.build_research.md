# Research: sources/meson/test cases/common/245 custom target index source/meson.build

## Purpose
This Meson build definition participates in the `245 custom target index source` regression case for custom target index source. It declares or composes build targets, tests, generated files, dependencies, or subdirectories that exercise Meson behavior rather than production library behavior.

## Important APIs/Data Structures
Important Meson APIs are `custom_target`, `executable`, `files`, `find_program`, `project`, `test`. Declared target/test entries include `executable:exe_separate`, `executable:exe_together`, `custom_target:step_1`, `custom_target:step_2_c`, `custom_target:step_2_h`, `custom_target:step_3`, `test:exe_separate`, `test:exe_together`. Dependency names are none visible; subdirectories are none visible; subprojects are none visible; discovered programs are `copyfile.py`, `copyfile2.py`; queried options are none visible.

## Control Flow
Meson evaluates this file during setup, resolves variables and helper objects, descends into subdirectories or subprojects when requested, and registers targets/tests for the backend. Build-time control then moves to generated custom commands, compilers, linkers, or test executables named here.

## Dependencies
Primary dependencies are Meson DSL functions plus any local source files in the case directory. Neighbor files in this scoped case include `code_source.c`, `copyfile.py`, `copyfile2.py`, `header_source.h`, `main.c`.

## Integration Points
The file is the integration point between the source fixture and Meson backend generation: it translates local C/C++/Python/JSON fixtures into targets, generated outputs, install checks, dependency checks, or edge-case configuration assertions.

## Risks
Changes can alter configure-time behavior, backend target names, dependency resolution, quoting, install metadata, or expected failure modes. Because these are regression fixtures, even simplifying a target can remove coverage for a Meson edge case.

## Test/Build Signals
Useful signals are successful `meson setup` for positive cases, expected configure failure for negative cases, target graph generation without name/path collisions, and passing `meson test` or install/introspection checks when the case defines them.
