# Research: sources/meson/mesonbuild/templates/valatemplates.py

## Purpose
Defines Vala sample templates for Meson's initializer, including executable and shared-library examples with tests.

## Important APIs/Data Structures
Template strings include `hello_vala_template`, `hello_vala_meson_template`, `lib_vala_template`, `lib_vala_test_template`, and `lib_vala_meson_template`. `ValaProject(FileImpl)` binds `source_ext='vala'`.

## Control Flow
The module only defines templates and a subclass. `FileImpl` performs actual file generation and template formatting.

## Dependencies
Imports `FileImpl`. Generated Meson code uses the `vala` and `c` languages, shared library creation, tests, install directories, and dependency overrides.

## Integration Points
Selected by `samplefactory._IMPL['vala']`.

## Risks
Generated namespace and function names derive from sanitized tokens. Vala also depends on C compilation and generated C artifacts, so toolchain availability matters.

## Test/Build Signals
Generated Vala samples should configure with Vala and C compilers, compile, and pass tests. Tests should verify executable and library templates plus dependency override behavior.
