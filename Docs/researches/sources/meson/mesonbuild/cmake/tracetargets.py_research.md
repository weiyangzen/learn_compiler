# Research: sources/meson/mesonbuild/cmake/tracetargets.py

## Purpose

`tracetargets.py` resolves CMake trace target properties into Meson dependency fragments. It follows CMake target link relationships, imported locations, framework paths, compile/interface options, and bare library names to produce include directories, link flags, compile args, libraries, and target dependencies.

## Important APIs/Data Structures

- `_get_framework_latest_version()` and `_get_framework_include_path()` inspect macOS framework header locations.
- `ResolvedTarget` stores resolved `include_directories`, `link_flags`, `public_link_flags`, `public_compile_opts`, `libraries`, and `target_dependencies`.
- `resolve_cmake_trace_targets(target_name, trace, env, clib_compiler=None, not_found_warning=...)` is the main resolver.

## Control Flow

Resolution starts with a queue containing the requested target name and a processed-target list. Each queue item is either a known CMake trace target, a direct linker flag/library, an absolute existing path, a framework path, or a bare library candidate.

Known targets contribute interface include directories, link options, compile definitions, compile options, imported library/location properties, direct link libraries, interface link libraries, and imported dependent libraries. The resolver chooses debug or release imported configuration using `cmake_is_debug(env)`.

Unknown absolute framework paths are split into `-F`, `-framework`, and public compile framework search options. Unknown bare names can be resolved through `clib_compiler.find_library()`.

The resolver preserves flag order because order-sensitive linker arguments such as frameworks and `-L`/`-l` pairs must not be sorted.

## Dependencies

- `common.cmake_is_debug()` for imported configuration selection.
- `mlog.debug()` for target diagnostics.
- `mesonlib.Version` for framework version comparison.
- `Path`, `re`, and typing helpers.
- Optional Meson C compiler or missing compiler object for bare library lookup.

## Integration Points

- `ConverterTarget.postprocess()` in `interpreter.py` calls `resolve_cmake_trace_targets()` to augment file-API targets with trace-derived interface data and transitive dependencies.
- `traceparser.py` supplies the `trace.targets` graph and target properties.
- Meson dependency and linker generation consume the returned libraries, flags, includes, and target dependency names.

## Risks

- Target traversal is breadth-first and property driven; unusual CMake transitive dependency semantics may not be exactly preserved.
- Bare library resolution depends on a C-like compiler being available and may warn or drop unresolved libraries.
- Framework parsing assumes standard `.framework` layouts and may not cover all Apple platform packaging variants.
- Imported configuration selection is simplified to debug/release preference.
- Cycles are avoided by `processed_targets`, but duplicate libraries and flags can still accumulate.

## Test/Build Signals

- Imported CMake packages should yield include directories, compile definitions, compile options, link flags, and libraries in Meson's dependency data.
- Debug builds should prefer `IMPORTED_*_DEBUG` when available; release-like builds should prefer release properties.
- Absolute framework dependencies should produce ordered `-F`, `-framework`, and compile search flags.
- Missing bare libraries should trigger the supplied `not_found_warning()` callback.
