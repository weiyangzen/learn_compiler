# Research: sources/meson/mesonbuild/cmake/data/preload.cmake

## Purpose

`preload.cmake` is injected into CMake subproject configuration so Meson can observe CMake state changes through trace output. It wraps selected CMake commands, records current source/build directories before delayed calls, and disables unsupported functions that would complicate Meson's CMake-to-Meson translation.

## Important APIs/Data Structures

- `MESON_PS_LOADED` prevents the preload script from being applied more than once.
- `MESON_PS_CMAKE_CURRENT_BINARY_DIR` and `MESON_PS_CMAKE_CURRENT_SOURCE_DIR` expose current CMake directory state to the trace parser.
- `MESON_PS_DELAYED_CALLS` lists functions whose trace handling is delayed: `add_custom_command`, `add_custom_target`, and `set_property`.
- Macros:
  - `meson_ps_execute_delayed_calls()` and `meson_ps_reload_vars()` are trace markers consumed by Python.
  - `meson_ps_disabled_function()` emits a warning for disabled functions.
  - `meson_ps_inspect_vars()` snapshots directory state and flushes delayed calls.
  - Wrapped `add_custom_command`, `add_custom_target`, and `set_property` call original underscored implementations after inspection.
- `set_source_files_properties()` is reimplemented to route source properties through `set_property(SOURCE ...)`.

## Control Flow

The script exits early if already loaded. It pushes CMake policy state, enables `CMP0054`, defines helper macros, wraps selected built-ins, disables `target_precompile_headers()`, initializes the delayed-call list, calls `meson_ps_reload_vars()`, and restores policy state.

During CMake execution, each wrapped command first calls `meson_ps_inspect_vars()`. That sets the current source/build directory variables and emits the delayed-call execution marker before delegating to the original command.

## Dependencies

- CMake macro/function semantics and policy `CMP0054`.
- CMake's convention that original wrapped commands are available with underscored names such as `_add_custom_command`.
- Python-side `CMakeTraceParser` handlers for `meson_ps_execute_delayed_calls`, `meson_ps_reload_vars`, and `meson_ps_disabled_function`.

## Integration Points

- `CMakeToolchain.generate()` includes this preload file when `MESON_PRELOAD_FILE` is defined.
- `CMakeInterpreter.configure()` writes this file into Meson's private data area and passes it to CMake through the generated toolchain file.
- `traceparser.py` reads the marker variables and delayed-call markers to reconstruct generated files, custom targets, source properties, and target dependencies.

## Risks

- Wrapping CMake built-ins depends on underscored original functions being available and compatible.
- Disabled `target_precompile_headers()` can lead to build differences for projects that require PCH behavior.
- The custom `set_source_files_properties()` implementation handles common `PROPERTIES` syntax but may not match every CMake edge case.
- Incorrect delayed-call ordering would make custom command paths and source properties attach to the wrong directory context.

## Test/Build Signals

- CMake trace output should include `meson_ps_*` calls and the `MESON_PS_CMAKE_CURRENT_*` variables.
- Projects using `add_custom_command()` or `add_custom_target()` should translate into Meson `custom_target()` nodes with correct working directories.
- Projects using `HEADER_FILE_ONLY` source properties should have those headers excluded from source compilation.
- Projects using `target_precompile_headers()` should produce a warning rather than unmodeled PCH translation.
