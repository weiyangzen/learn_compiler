# Research: sources/meson/mesonbuild/templates/objctemplates.py

## Purpose
Defines Objective-C sample templates for Meson's initializer, including executable and shared-library layouts with headers and tests.

## Important APIs/Data Structures
Template strings include `lib_h_template`, `lib_objc_template`, `lib_objc_test_template`, `lib_objc_meson_template`, `hello_objc_template`, and `hello_objc_meson_template`. `ObjCProject(FileHeaderImpl)` binds `source_ext='m'`, `header_ext='h'`, and Meson version `1.3.0`.

## Control Flow
The module is declarative. File creation is performed by inherited `FileHeaderImpl` methods after sample-factory selection.

## Dependencies
Imports `FileHeaderImpl`. Generated Meson code uses the `objc` language, shared libraries, tests, installed headers, and dependency overrides.

## Integration Points
Selected by `samplefactory._IMPL['objc']`.

## Risks
Objective-C compiler/runtime availability is platform-dependent. Generated names and export macro conventions must remain valid for C-family headers.

## Test/Build Signals
Generated Objective-C samples should compile and pass tests on supported toolchains. Tests should cover executable and library generation paths.
