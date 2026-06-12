# Research: sources/meson/mesonbuild/modules/snippets.py

## Purpose

This file implements the `snippets` module, currently centered on generating a reusable C/C++ symbol visibility header. The helper writes a header into the build directory with export/import macros for Windows, Cygwin, OS/2, GCC-style visibility, and static-library builds.

## Important APIs/Data Structures

- `SnippetsModule`: `NewExtensionModule` exposing `symbol_visibility_header`.
- `SymbolVisibilityHeaderKW`: typed keyword shape for `namespace`, `api`, `compilation`, `static_compilation`, and `static_only`.
- `symbol_visibility_header_method()`: writes the header and returns a built `mesonlib.File`.

## Control Flow

`initialize()` returns a new `SnippetsModule`. `symbol_visibility_header_method()` accepts the output header name, derives a macro namespace from the explicit namespace or project name, normalizes it with `mesonlib.underscorify().upper()`, and prefixes an underscore if the namespace starts with a digit. It then chooses macro names for API, compilation, and static compilation markers. If `static_only` is not supplied, it checks Meson's `default_library` option and treats static defaults as static-only. The method builds the header text, optionally predefines the static compilation macro, writes the file under the current build subdir, and returns it as a generated file.

## Dependencies

The module depends on `textwrap`, `Path`, Meson's typed kwarg decorators, `mesonlib.File`, project metadata from `ModuleState`, and the `default_library` option. It performs direct filesystem output into the build directory.

## Integration Points

Consumers can import `snippets`, call `symbol_visibility_header()`, and use the returned built file in target sources, include installation, or configure-style workflows. The generated macros integrate with C-family headers by expanding `<API>` to exported or imported `extern` declarations depending on compilation macros.

## Risks

The method writes files eagerly during configure, so path validity and repeat configure behavior matter. Namespace derivation assumes the normalized namespace is non-empty before indexing `namespace[0]`. The generated SPDX line is literal content and should remain aligned with Meson's intended licensing snippet. Macro behavior is intentionally generic and may not fit projects needing C++ classes, no `extern`, or nonstandard visibility policies.

## Test/Build Signals

Signals include configure tests confirming the header is created in the build subdir, macro names are derived correctly from project names and explicit kwargs, `static_only` follows `default_library`, and C/C++ targets can include the returned file.
