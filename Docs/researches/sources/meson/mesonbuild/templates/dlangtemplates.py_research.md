# Research: sources/meson/mesonbuild/templates/dlangtemplates.py

## Purpose
Defines D language sample templates for Meson's initializer, including executable, library, test, dependency override, and optional Dub file generation.

## Important APIs/Data Structures
Template strings include `hello_d_template`, `hello_d_meson_template`, `lib_d_template`, `lib_d_test_template`, and `lib_d_meson_template`. `DlangProject(FileImpl)` binds `source_ext='d'` and extends `lib_kwargs()` with `module_file`.

## Control Flow
Template selection is declarative. `FileImpl` creates files and calls `DlangProject.lib_kwargs()` so D module declarations match the generated source names.

## Dependencies
Imports `FileImpl`. Generated Meson code uses the `d` language, D shared libraries, tests, dependency overrides, and Meson's `dlang` module when `dub` is found.

## Integration Points
Selected by `samplefactory._IMPL['d']` for D sample initialization.

## Risks
D module names are derived from sanitized lowercase project tokens. Dub generation is conditional and may not be available. Placeholder consistency with `module_file` is required.

## Test/Build Signals
Generated D samples should compile and run tests with a D compiler. Tests should also inspect optional Dub metadata paths when `dub` is available.
