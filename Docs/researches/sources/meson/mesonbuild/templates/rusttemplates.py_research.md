# Research: sources/meson/mesonbuild/templates/rusttemplates.py

## Purpose
Defines Rust sample templates for Meson's initializer, including executable and library project examples.

## Important APIs/Data Structures
Template strings include `lib_rust_template`, `lib_rust_meson_template`, `hello_rust_template`, and `hello_rust_meson_template`. `RustProject(FileImpl)` binds `source_ext='rs'`, has no separate library test template, raises Meson version to `1.3.0`, and adds `crate_file` in `lib_kwargs()`.

## Control Flow
`FileImpl` handles generation. The Rust subclass only supplies templates and crate-name data for formatting.

## Dependencies
Imports `FileImpl`. Generated Meson code uses the `rust` language, Rust crate naming, `executable`, `test`, and library construction.

## Integration Points
Selected by `samplefactory._IMPL['rust']`.

## Risks
Rust crate names are derived from sanitized project tokens. The lack of a separate test source means library testing semantics differ from other languages and rely on generated Meson/Rust code.

## Test/Build Signals
Generated Rust samples should compile and pass the basic executable test. Library sample tests should validate the intended Rust target behavior without expecting a separate test template file.
