# Research: sources/meson/mesonbuild/machinefile.py

## purpose

`machinefile.py` parses Meson native and cross machine files into typed section dictionaries. It supports Meson's mini expression syntax for machine-file values, expands path placeholders, and centralizes loading into `MachineFileStore` so setup and environment code can consume native and cross configuration uniformly.

## important APIs/data structures

- `MachineFileParser(filenames, sourcedir)` reads one or more INI-like files through `CmdLineFileParser`, then exposes parsed content in `sections`.
- `parse_machine_files(filenames, sourcedir)` is the functional entry point returning `{section_name: {key: value}}`.
- `MachineFileStore(native_files, cross_files, source_dir)` holds `native` and `cross` parsed dictionaries.
- `constants` begins with `True`, `False`, and `~`, then is extended by a `[constants]` section.
- `ElementaryOptionValues` covers the returned scalar/list values: strings, booleans, numbers, and string arrays.

## control flow

The parser reads each file as UTF-8, replaces `@GLOBAL_SOURCE_ROOT@` and `@DIRNAME@`, and feeds the result to `CmdLineFileParser`. It parses `[constants]` first, then parses every other section. For each key/value pair it validates that the variable name has no whitespace or quotes, escapes Windows backslashes, parses the value with `mparser.Parser(..., machinefile=True)`, and evaluates the first AST line. Evaluation accepts string, boolean, number, parenthesized, array, identifier, and limited arithmetic nodes. `+` concatenates strings or string lists; `/` joins two strings as a path.

## dependencies

The file depends on `configparser` for parser errors, `os` for home/path handling, `mparser` for value ASTs, `CmdLineFileParser` for command-line-style machine files, and `MesonException` for user-facing failures. Type-only dependencies reference Meson's option value types.

## integration points

Setup/configuration code can instantiate `MachineFileStore` with user-provided native and cross files. The resulting dictionaries feed Meson's machine definitions, binaries, built-in options, paths, and project properties. Placeholder expansion connects machine files to the source directory and to the directory containing each machine file.

## risks

The evaluator intentionally supports only a small expression subset; unsupported nodes become `MesonException`, which is good for safety but can surprise users expecting general Meson syntax. Variable lookup uses the current section scope plus constants, so ordering within a section matters. Backslash doubling is important for Windows paths and could affect values intentionally containing escapes. Multiple files are read into one parser, so later definitions can interact with earlier content through the shared parser state.

## test/build signals

Useful tests cover malformed UTF-8, config syntax errors, invalid variable names, undefined constants, empty values, `+` and `/` evaluation, per-file `@DIRNAME@`, and merged native/cross file behavior. Build-level signals are failures during `meson setup` with native or cross files and correct values visible through configuration/introspection.
