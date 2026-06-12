# Research: sources/meson/mesonbuild/templates/mesontemplates.py

## Purpose
Provides the high-level entry point that creates a Meson sample project from initializer options.

## Important APIs/Data Structures
`create_meson_build(options)` is the only function. It calls `sample_generator(options)` and dispatches to `create_executable()` or `create_library()` based on `options.type`.

## Control Flow
The function constructs the language-specific project implementation, checks whether the requested type is `executable`, and otherwise treats it as a library request.

## Dependencies
Imports `sample_generator` from `samplefactory.py` and typing-only `Arguments`.

## Integration Points
Called by Meson's `minit` command to materialize `meson.build` and sample source files.

## Risks
Any `options.type` value other than literal `executable` takes the library path, so upstream option validation is required. Errors in language mapping propagate from `samplefactory`.

## Test/Build Signals
Tests should call this through initializer fixtures for executable and library types and verify the expected files are generated for each supported language.
