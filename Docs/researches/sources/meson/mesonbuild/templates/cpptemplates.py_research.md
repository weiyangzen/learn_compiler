# Research: sources/meson/mesonbuild/templates/cpptemplates.py

## Purpose
Defines C++ sample project templates for Meson's project initializer, including executable, shared library, header, test, pkg-config, and dependency override snippets.

## Important APIs/Data Structures
Template strings include `hello_cpp_template`, `hello_cpp_meson_template`, `lib_hpp_template`, `lib_cpp_template`, `lib_cpp_test_template`, and `lib_cpp_meson_template`. `CppProject(FileHeaderImpl)` binds `source_ext='cpp'`, `header_ext='hpp'`, and raises the template Meson version to `1.3.0`.

## Control Flow
No runtime generation occurs at import beyond class definition. `sampleimpl.FileHeaderImpl` later calls the selected template properties to create source, header, test, and `meson.build` files.

## Dependencies
Imports `FileHeaderImpl` and typing-only `Arguments`. The generated Meson template uses `cpp`, `shared_library`, `declare_dependency`, `install_headers`, and the `pkgconfig` module.

## Integration Points
Selected by `samplefactory._IMPL['cpp']` and used by `mesontemplates.create_meson_build()`.

## Risks
String placeholders must match `FileHeaderImpl.lib_kwargs()`. The generated C++ API export macro and pkg-config metadata must stay compatible with Meson's sample project conventions.

## Test/Build Signals
`meson init --language cpp` should create compilable executable and library samples. Tests should verify generated `.cpp`, `.hpp`, test, dependency override, installed header, and pkg-config snippets.
