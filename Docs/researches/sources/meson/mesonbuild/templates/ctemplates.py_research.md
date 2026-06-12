# Research: sources/meson/mesonbuild/templates/ctemplates.py

## Purpose
Defines C sample project templates for Meson's initializer, including executable and shared-library layouts with headers, tests, installation, and pkg-config generation.

## Important APIs/Data Structures
Template strings include `lib_h_template`, `lib_c_template`, `lib_c_test_template`, `lib_c_meson_template`, `hello_c_template`, and `hello_c_meson_template`. `CProject(FileHeaderImpl)` binds `source_ext='c'`, `header_ext='h'`, and Meson version `1.3.0`.

## Control Flow
The module defines templates and a project class. Actual file creation is inherited from `FileHeaderImpl`, which formats these templates with tokens and source/header names.

## Dependencies
Imports `FileHeaderImpl`. Generated Meson code uses C project setup, symbol visibility args, `shared_library`, tests, dependency overrides, installed headers, and pkg-config generation.

## Integration Points
Selected by `samplefactory._IMPL['c']` and used by `meson init --language c`.

## Risks
The template includes export macros and install metadata that must stay portable across compilers. Generated function names use a three-character token prefix from `FileImpl`, which can collide for similarly named projects.

## Test/Build Signals
Generated C executable and library projects should configure, compile, install headers, produce pkg-config files, and pass the basic test.
