# Research: sources/meson/mesonbuild/modules/windows.py

## Purpose

This file implements Meson's `windows` extension module, specifically resource compilation via `windows.compile_resources()`. It detects the available Windows resource compiler, normalizes command lines across MS `rc`, GNU `windres`, and Wine `wrc`, and emits custom targets for `.rc` inputs.

## Important APIs/Data Structures

- `ResourceCompilerType`: enum with `windres`, `rc`, and `wrc`.
- `WindowsModule`: extension module exposing `compile_resources`.
- `_find_resource_compiler()`: locates and classifies the resource compiler, caching the result.
- `detect_compiler()`: selects a C or C++ compiler required for RC wrapper integration.
- `CompileResources`: keyword shape for dependency files, target dependencies, include directories, implicit include behavior, and extra args.

## Control Flow

`compile_resources()` copies user args, converts dependency files to Meson file objects, adds include directories for dependent custom targets, and appends explicit/implicit include args. It then calls `_find_resource_compiler()`, which first checks configured `windres`, then searches compiler-family-appropriate tools (`rc`/`llvm-rc` for MSVC-like compilers, `windres`/`llvm-windres` otherwise), and probes command output to classify the tool.

For each source, including strings, `File` objects, `CustomTargetIndex`, or all outputs of a `CustomTarget`, `compile_resources()` sanitizes target names and chooses output suffix/command form. MS `rc` produces `.res` and is wrapped through `meson --internal rc` with the selected C/C++ compiler for dependency handling. `windres` and `wrc` produce `.o`; `windres` also receives preprocessor depfile flags. The method returns a list of `CustomTarget` objects.

## Dependencies

The module depends on Meson environment compiler metadata, external resource compiler programs, `mesonlib.Popen_safe`, `build.CustomTarget`, include-dir helpers from `ModuleState`, dependency keyword definitions, and platform-specific deletion-safe path handling indirectly through Meson build infrastructure.

## Integration Points

Projects import `windows` and pass the returned resource objects to Windows executables or libraries. The module integrates with Meson's configured binary lists, environment tool discovery, build command wrapper, backend target directories, and dependency tracking through depfiles, `depend_files`, and `extra_depends`.

## Risks

Resource compiler detection is cached and hardcoded to the host machine, with a FIXME noting missing `native: true` handling. Command output regexes must stay compatible with tool versions. `windres` has a known MinGW bug with spaces in arguments, so the module warns but cannot guarantee correctness. Multi-output custom targets and custom target indexes require careful generated naming to avoid collisions.

## Test/Build Signals

Signals include tests for RC, windres, and wrc command generation; configured binary lookup versus fallback discovery; source handling for strings, `File`, `CustomTarget`, and `CustomTargetIndex`; depfile behavior; include propagation from custom target dependencies; and build tests linking generated `.res` or `.o` resources into Windows targets.
