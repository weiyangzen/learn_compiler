# Research: sources/meson/mesonbuild/templates/cstemplates.py

## Purpose
Defines C# sample templates for Meson's initializer, covering executable and shared-library style projects with tests.

## Important APIs/Data Structures
Template strings include `hello_cs_template`, `hello_cs_meson_template`, `lib_cs_template`, `lib_cs_test_template`, and `lib_cs_meson_template`. `CSharpProject(ClassImpl)` binds `source_ext='cs'` and class-based naming.

## Control Flow
The module is declarative. `ClassImpl` uses the templates to create a capitalized class source file, optional test class file, and `meson.build`.

## Dependencies
Imports `ClassImpl`. Generated Meson code uses C# language project setup, `shared_library`, `executable`, `test`, `declare_dependency`, and `meson.override_dependency`.

## Integration Points
Selected by `samplefactory._IMPL['cs']` for `meson init` C# projects.

## Risks
Class names are derived by simple capitalization of a sanitized token, which may not satisfy all C# naming expectations. Placeholder mismatch would break generation.

## Test/Build Signals
Generated C# samples should build and run their test under a configured C# compiler/runtime. Tests should check source naming, executable naming, dependency formatting, and library/test linkage.
