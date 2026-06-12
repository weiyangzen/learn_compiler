# Research: sources/meson/mesonbuild/templates/fortrantemplates.py

## Purpose
Defines Fortran sample templates for Meson's initializer, including executable and shared-library projects with module-style source and tests.

## Important APIs/Data Structures
Template strings include `lib_fortran_template`, `lib_fortran_test_template`, `lib_fortran_meson_template`, `hello_fortran_template`, and `hello_fortran_meson_template`. `FortranProject(FileImpl)` binds `source_ext='f90'` and Meson version `1.3.0`.

## Control Flow
The module defines constants and class properties only. `FileImpl` formats templates using standard library kwargs such as `function_name`, `source_file`, and `test_source_file`.

## Dependencies
Imports `FileImpl`. Generated Meson code uses the `fortran` language, shared library creation, tests, install rules, and dependency overrides.

## Integration Points
Selected by `samplefactory._IMPL['fortran']`.

## Risks
Generated function/module names come from sanitized project tokens and must remain valid Fortran identifiers. Fortran module file behavior can vary by compiler, though the sample is simple.

## Test/Build Signals
Generated Fortran samples should configure and compile with available Fortran compilers and pass the basic test target.
