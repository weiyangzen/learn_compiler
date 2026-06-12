# Research: sources/meson/mesonbuild/templates/sampleimpl.py

## Purpose
Provides abstract and shared implementation logic for generating sample source files and `meson.build` files across languages.

## Important APIs/Data Structures
`SampleImpl` stores normalized project tokens, version, dependencies, source list, and abstract template properties. `ClassImpl` handles class-named languages like Java/C#. `FileImpl` handles file-named languages. `FileHeaderImpl` extends `FileImpl` with header creation.

## Control Flow
Constructors detect source names from provided `srcfiles` or generate defaults. `create_executable()` and `create_library()` write source/test/build files only when missing, unless `force` allows replacing `meson.build`. Formatting helpers produce Meson dependency and source-list snippets.

## Dependencies
Uses `Path`, `os`, `re`, `abc`, and Meson's `SimpleABC`. Type-only `Arguments` comes from `minit`.

## Integration Points
All language-specific template classes inherit from these bases. `samplefactory` selects a subclass; `mesontemplates` invokes its creation methods.

## Risks
File writes happen in the current working directory. Existing source files are preserved, but `meson.build` can be overwritten with `force`. Name sanitization is simple and can produce collisions or language-invalid edge cases.

## Test/Build Signals
Tests should cover default source detection, user-supplied `srcfiles`, force behavior, dependency formatting, header generation, and class/file naming differences.
