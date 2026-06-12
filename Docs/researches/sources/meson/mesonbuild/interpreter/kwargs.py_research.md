# Research: sources/meson/mesonbuild/interpreter/kwargs.py

## Purpose
`kwargs.py` is Meson's static typing companion for interpreter keyword arguments. It defines `TypedDict` shapes and small aliases for the keyword dictionaries returned by the runtime `typed_kwargs()` validators, making interpreter functions, build target constructors, dependency APIs, install helpers, and test helpers type-checkable.

## Important APIs/Data Structures
- `NativeKW`, `ExtractRequired`, and `ExtractSearchDirs` are reusable keyword fragments for common `native`, `required`, and search-directory patterns.
- `BaseTest`, `FuncBenchmark`, and `FuncTest` model `test()` and `benchmark()` keyword payloads.
- `RunTarget`, `CustomTarget`, `GeneratorProcess`, `VcsTag`, and `ConfigureFile` describe command-generation and configure-file call contracts.
- `_BaseBuildTarget`, `BuildTarget`, `Executable`, `StaticLibrary`, `SharedLibrary`, `SharedModule`, `Library`, `BuildTargetFunc`, and `Jar` encode target construction keyword sets.
- `FuncDeclareDependency` and `FuncDependency` capture dependency declaration and lookup keyword shapes.
- `TestArgs`, `TargetDepends`, `CustomTargetInputs`, and `RustAbi` centralize frequently reused union types.

## Control Flow
This file has no runtime control flow beyond class creation. Its `TypedDict` definitions are imported by interpreter implementations and type-checking helpers so decorated functions can annotate the already-normalized `kwargs` object they receive after validation.

The definitions compose through inheritance where Meson DSL APIs share fields. For example, `FuncTest` extends `FuncBenchmark`, which extends `BaseTest`; build target dictionaries extend `_BaseBuildTarget` and mix in executable, static-library, shared-library, and library-specific fields.

## Dependencies
- Meson build model classes from `mesonbuild.build`.
- Compiler and language typing from `mesonbuild.compilers`.
- Dependency classes and enums from `mesonbuild.dependencies.base`.
- Interpreter option and feature helpers from `interpreterbase`, `options`, and `type_checking`.
- `typing_extensions` for `TypedDict`, `Literal`, `Protocol`, and `NotRequired`.

## Integration Points
- `interpreter.py`, `interpreterobjects.py`, module code, and dependency handling use these `TypedDict`s as precise annotations for `kwargs`.
- `type_checking.py` exports the matching `KwargInfo` lists that produce the runtime dictionaries described here.
- Build target creation relies on these shapes to document which keyword sets are valid for `executable()`, `library()`, `build_target()`, and related APIs.

## Risks
- These annotations must stay synchronized with `type_checking.py`; drift can hide real interpreter bugs or cause false type-checker confidence.
- Large union fields such as command, source, input, and dependency lists can admit objects that require later semantic validation.
- Inherited `TypedDict`s make field ownership less obvious, especially for `BuildTargetFunc` and `Library`, so new keywords can be added to the wrong layer.

## Test/Build Signals
- Static checks with mypy or pyright are the strongest signal for this file.
- Runtime Meson DSL tests for targets, dependencies, installs, tests, and custom targets indirectly validate that annotations match validator output.
- Import failures here break interpreter startup because many interpreter modules import these aliases.
