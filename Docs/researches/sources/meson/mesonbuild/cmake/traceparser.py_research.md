# Research: sources/meson/mesonbuild/cmake/traceparser.py

## Purpose

`traceparser.py` parses CMake trace output into Meson-consumable state. It reconstructs CMake variables, cache entries, imported/interface/normal targets, target properties, custom commands, source header markers, dependencies, and fatal messages from either human trace format or CMake JSON trace format.

## Important APIs/Data Structures

- `CMakeTraceLine` represents one traced function call with file, line, lowercased function name, and args.
- `CMakeCacheEntry` stores cache value list and type.
- `CMakeTarget` stores name, type, properties, imported flag, dependencies, and current source/build directory.
- `CMakeGeneratorTarget` extends `CMakeTarget` for custom command outputs, commands, and working directory.
- `CMakeTraceParser` stores global variables, variables by file, targets, cache, explicit headers, custom targets, delayed commands, stored commands, errors, and supported function handlers.
- Public helpers include `trace_args()`, `requires_stderr()`, `parse()`, `get_cmake_var()`, `get_first_cmake_var_of()`, `var_to_str()`, and `var_to_bool()`.

## Control Flow

Construction selects `json-v1` tracing for CMake 3.17 or newer and human tracing for older versions. `trace_args()` returns the correct CMake trace flags and redirects trace output to a file when supported.

`parse()` loads trace text from stderr or `cmake_trace.txt`, lexes it, and performs a primary pass. Supported CMake calls update parser state; delayed calls from the preload script are stored until `meson_ps_execute_delayed_calls()` is encountered.

After the primary pass, the parser evaluates generator expressions across variables, cache entries, explicit headers, target names/properties/dependencies, and custom target command data. It then strips target property whitespace.

Function handlers model common CMake calls: `set`, `unset`, `add_executable`, `add_library`, `add_custom_command`, `add_custom_target`, `set_property`, `set_target_properties`, `target_*` option commands, `add_dependencies`, and fatal `message()` calls.

## Dependencies

- `generator.parse_generator_expressions()` for post-pass expression resolution.
- `common.CMakeException` for parse errors.
- `mesonlib.version_compare()` for trace-format selection.
- `mlog` for warnings, debug messages, deprecation notices, and disabled-function notices.
- `Path`, `lru_cache`, `re`, `json`, and `textwrap`.

## Integration Points

- `CMakeInterpreter.configure()` creates the parser and passes `trace_args()` to CMake.
- `CMakeInterpreter.analyse()` calls `parse()` and consumes `targets`, `custom_targets`, `explicit_headers`, and `errors`.
- `CMakeToolchain.update_cmake_compiler_state()` uses `vars_by_file` and `cache` to build cached compiler-state data.
- `preload.cmake` emits the `meson_ps_*` markers consumed by special parser handlers.
- `tracetargets.py` resolves link/interface dependencies from parsed targets.

## Risks

- Human trace parsing is regex based and loses quoting fidelity; `_guess_files()` is a heuristic for paths with spaces.
- Not all CMake commands and target properties are modeled, especially non-imported executable details and object libraries in trace mode.
- CMake scoping is approximated; `set()` inside functions can incorrectly affect global parser state.
- Delayed-command correctness depends on the preload script being loaded before relevant CMake calls.
- Generator-expression evaluation can turn invalid command executables into empty strings, which raises only after postprocessing.

## Test/Build Signals

- For CMake 3.17+, trace output should parse as JSON lines after the version line.
- For older CMake, `--trace --trace-expand` output should still produce targets and variables, with deprecation warning.
- Fatal CMake `message(FATAL_ERROR ...)` calls should populate `errors`.
- Custom commands should produce `CMakeGeneratorTarget` entries with resolved outputs, commands, dependencies, and working directories.
- Source properties with `HEADER_FILE_ONLY` should populate `explicit_headers`.
