# Research: sources/meson/mesonbuild/cmake/interpreter.py

## Purpose

`interpreter.py` is the main CMake subproject translator. It configures a CMake project, reads file-API and trace data, converts CMake targets/custom commands into intermediate converter objects, and emits a Meson parser AST that pretends the CMake project was written as Meson build definitions.

## Important APIs/Data Structures

- Constants map and filter CMake semantics: `DISABLE_POLICY_WARNINGS`, `BUILDTYPE_MAP`, `TARGET_TYPE_MAP`, `SKIP_TARGETS`, and flag/library blacklists.
- `_sanitize_cmake_name()` converts CMake names into legal Meson target variable names.
- `OutputTargetMap` indexes converter targets by CMake name, artifact name/path, and generated output name/path.
- `ConverterTarget` models normal CMake build targets, including sources, generated files, includes, compile/link args, install data, object libraries, public dependency info, and Meson function type.
- `ConverterCustomTarget` models CMake `add_custom_command()` and `add_custom_target()` outputs and commands.
- `CustomTargetReference` points to one output of a multi-output custom target.
- `CMakeInterpreter` orchestrates configure, analysis, AST generation, and target lookup.

## Control Flow

`configure()` finds CMake, creates a trace parser, writes the preload script and toolchain file, prepares file-API requests, builds CMake arguments, forces locale `C`, runs CMake, and raises `CMakeException` on configuration failure.

`initialise()` calls `configure()`, loads file-API replies, extracts buildsystem input files, codemodel configurations, and project version.

`analyse()` parses CMake trace output, converts codemodel targets into `ConverterTarget` objects, adds trace-only interface targets, converts trace custom targets, builds `OutputTargetMap`, postprocesses custom and normal targets, links internal targets, resolves object libraries, transfers dependencies away from header-only targets, and logs the resulting target count.

`pretend_to_be_meson()` builds `mparser` AST nodes. It emits a `project()` call, recursively orders custom targets and build targets, detects dependency cycles, generates `include_directories()`, `files()`, build-target calls, `custom_target()` calls via `meson --internal cmake_run_ctgt`, and `declare_dependency()` calls.

## Dependencies

- Local CMake helpers: `common.py`, `fileapi.py`, `executor.py`, `toolchain.py`, `traceparser.py`, and `tracetargets.py`.
- Meson infrastructure: `mlog`, `mesonlib`, `options`, `OptionKey`, `DataFile`, `MachineChoice`, `OrderedSet`, path helpers, compiler suffix tables, `ExternalProgram`, forbidden target names, and `mparser` AST node classes.
- Environment and backend objects supply source/build directories, install prefix, compiler/linker state, backend name, and exe-wrapper configuration.

## Integration Points

- Meson CMake subproject handling uses `CMakeInterpreter.initialise()`, `analyse()`, and `pretend_to_be_meson()` to import a CMake project.
- `target_info()` and `target_list()` expose translated target metadata to higher-level dependency/subproject APIs.
- Generated custom targets invoke `meson --internal cmake_run_ctgt`, linking this translator to Meson's internal CMake custom-target runner.
- `DataFile('cmake/data/preload.cmake')` and `CMakeToolchain` connect Python translation with CMake execution-time tracing.

## Risks

- Translation is heuristic: CMake behavior that depends on generator-specific build graph details, unsupported target types, or unsupported functions can be lost.
- Flag blacklists intentionally remove warning, optimization, debug, machine, and default Windows libraries, which can change behavior if a project relied on them.
- Path normalization filters files outside the CMake subproject and may ignore missing paths, leading to later build errors.
- Object-library handling includes a Visual Studio linker workaround that appends sources instead of using object extraction.
- Cycle detection is local to generated ordering and can raise on dependency graphs CMake itself accepts.
- Multi-output custom target conflict renaming changes output filenames in Meson while preserving original output mapping for the runner.

## Test/Build Signals

- Successful import logs CMake configure success and `CMake project <name> <version> has <n> build targets`.
- Generated Meson AST should contain the expected target functions, `declare_dependency()` nodes, and `custom_target()` commands.
- `target_list()` should expose original CMake target names, while `target_info()` should resolve both sanitized and original names.
- Projects with generated headers should build in correct order through generated source references.
- Failures should surface as `CMakeException` with the last fatal CMake message when available.
