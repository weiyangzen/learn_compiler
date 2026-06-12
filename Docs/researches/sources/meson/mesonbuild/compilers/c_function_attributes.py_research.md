# Research: sources/meson/mesonbuild/compilers/c_function_attributes.py

## Purpose

`c_function_attributes.py` provides compile-test source snippets for Meson's `has_function_attribute()` checks. It maps attribute names to small C or C++ snippets that exercise compiler support for GNU-style attributes, MSVC declspecs, visibility controls, weak references, and related constructs.

## Important APIs/Data Structures

- `C_FUNC_ATTRIBUTES` maps attribute identifiers to C source fragments.
- `CXX_FUNC_ATTRIBUTES` overrides C snippets for C++ cases where name mangling or language rules differ.
- Covered C attributes include `alias`, `aligned`, `alloc_size`, `always_inline`, `cold`, `const`, `constructor`, `deprecated`, `dllexport`, `dllimport`, `fallthrough`, `format`, `ifunc`, `malloc`, `noreturn`, `packed`, `section`, `visibility:*`, `warn_unused_result`, `weak`, `weakref`, and `retain`.

## Control Flow

This file has no runtime control flow beyond module import. Consumers look up a snippet by attribute name and pass it to compiler feature-check logic. `CCompiler.attribute_check_func()` raises an error for unknown names instead of probing arbitrary text.

## Dependencies

- No Python imports are required.
- The snippets depend on compiler support for C, C++, GNU `__attribute__`, and MSVC `__declspec` syntax as appropriate.
- The file includes licensing comments noting the snippets are based on autoconf-archive material.

## Integration Points

- `compilers/c.py` imports `C_FUNC_ATTRIBUTES` for `CCompiler.attribute_check_func()`.
- C++ compiler support can use `CXX_FUNC_ATTRIBUTES` to handle `alias` and `ifunc` under `extern "C"`.
- Meson feature-detection APIs compile these snippets during configuration.

## Risks

- Snippets must be minimal but semantically valid across many compilers and platforms; a bad snippet can report false negatives.
- Attribute syntax evolves, so new compilers may support an attribute with slightly different constraints than the snippet assumes.
- Some snippets intentionally trigger declarations without definitions or use platform-specific section names.
- `CXX_FUNC_ATTRIBUTES` only overrides attributes that need C++ special handling; other C snippets may still be unsuitable for future C++ checks.

## Test/Build Signals

- `has_function_attribute()` tests should compile positive snippets on compilers that support each attribute.
- Unknown attribute names should fail before compilation through the compiler class.
- C++ checks for `alias` and `ifunc` should use the C++ overrides and avoid mangling-related false failures.
- Cross-platform tests should cover MSVC declspec snippets and Apple-specific section handling.
