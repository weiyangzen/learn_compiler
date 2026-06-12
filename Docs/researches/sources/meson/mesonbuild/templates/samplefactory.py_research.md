# Research: sources/meson/mesonbuild/templates/samplefactory.py

## Purpose
Maps Meson initializer language names to concrete sample project implementation classes.

## Important APIs/Data Structures
`_IMPL` maps language keys such as `c`, `cpp`, `cs`, `cuda`, `objc`, `objcpp`, `java`, `d`, `rust`, `fortran`, and `vala` to template classes. `sample_generator(options)` returns `_IMPL[options.language](options)`.

## Control Flow
The module imports all concrete template classes, builds the mapping, and performs direct dictionary lookup when requested.

## Dependencies
Depends on every language-specific template module and typing-only base class types.

## Integration Points
Used by `mesontemplates.create_meson_build()` and ultimately Meson's `minit` command.

## Risks
Direct lookup raises `KeyError` if upstream validation allows an unsupported language. Importing this module imports every template module, so language modules should remain lightweight.

## Test/Build Signals
Tests should verify every advertised `meson init` language maps to the expected implementation class and that unsupported languages are rejected before this layer or fail predictably.
