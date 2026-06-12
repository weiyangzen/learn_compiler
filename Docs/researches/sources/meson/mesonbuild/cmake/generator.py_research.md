# Research: sources/meson/mesonbuild/cmake/generator.py

## Purpose

`generator.py` evaluates a supported subset of CMake generator expressions after trace parsing. It lets Meson resolve common boolean, string, version, build/install interface, and target-reference expressions embedded in CMake properties, paths, and command arguments.

## Important APIs/Data Structures

- `parse_generator_expressions(raw, trace, context_tgt=None)` is the only public function.
- The local `supported` dispatch table implements expression handlers such as `BOOL`, `AND`, `OR`, `IF`, `STREQUAL`, `VERSION_*`, `BUILD_INTERFACE`, `INSTALL_INTERFACE`, `TARGET_EXISTS`, `TARGET_PROPERTY`, and `TARGET_FILE`.
- Target lookup uses `trace.targets` and optionally `context_tgt.properties`.

## Control Flow

The function returns immediately when the input string contains no `$<`. Otherwise it scans the string character by character, recursively parsing nested `$<...>` expressions. Each expression is split into a function name and arguments at the first colon, then evaluated through the supported-function table.

`TARGET_PROPERTY` reads properties from either the current target context or an explicitly named target. `TARGET_FILE` selects an imported target location or import library, preferring debug or release configurations based on `cmake_is_debug(trace.env)`.

Unknown expressions produce a non-fatal warning and evaluate to an empty string.

## Dependencies

- `mesonlib.version_compare()` for version generator expressions.
- `mlog.warning()` for unknown or unresolvable expressions.
- `common.cmake_is_debug()` for imported target configuration selection.
- `CMakeTraceParser` and `CMakeTarget` shapes from `traceparser.py`.

## Integration Points

- `traceparser.py` calls `parse_generator_expressions()` after its primary pass to resolve variables, cache entries, target properties, explicit headers, custom target outputs, commands, and working directories.
- `tracetargets.py` and `interpreter.py` then consume the resolved properties and paths.

## Risks

- Only a subset of CMake generator expressions is implemented; unsupported expressions can silently drop important data after a warning.
- The parser is custom and not a full CMake grammar, so deeply unusual nested or escaped expressions may be mis-evaluated.
- `IF` assumes three comma-separated fields and can fail on malformed expressions.
- `TARGET_FILE` only handles imported target location/import-library properties and does not model every CMake target-file variant.
- Semicolon joining and splitting can be lossy when property values legitimately contain semicolons.

## Test/Build Signals

- Trace parsing should warn once for unknown generator expressions.
- Imported targets with `IMPORTED_CONFIGURATIONS` should resolve to debug or release locations according to Meson build options.
- Include directories using `$<BUILD_INTERFACE:...>` should be retained, while `$<INSTALL_INTERFACE:...>` should be dropped.
- CMake projects with target property expressions should result in concrete Meson compile/link args rather than raw `$<...>` strings.
