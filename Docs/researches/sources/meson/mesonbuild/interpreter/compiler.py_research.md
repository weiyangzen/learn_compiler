# Research: sources/meson/mesonbuild/interpreter/compiler.py

## Purpose

This file exposes compiler functionality to Meson's DSL through interpreter object holders. It wraps low-level compiler implementations in `CompilerHolder`, validates and normalizes method arguments and keyword arguments, translates Meson include directories and dependencies into compiler-ready arguments, logs feature checks, handles `required`/disabled feature semantics, and returns primitive values or build objects usable from `meson.build` files. It also wraps `RunResult` in `TryRunResultHolder` for `compiler.run()` results.

## Important APIs and Data Structures

- `_TestMode` distinguishes compiler-argument checks from linker-argument checks.
- `TryRunResultHolder` exposes `returncode()`, `compiled()`, `stdout()`, and `stderr()` methods on a held `RunResult`.
- Reusable `KwargInfo` definitions such as `_ARGS_KW`, `_DEPENDENCIES_KW`, `_PREFIX_KW`, `_NO_BUILTIN_ARGS_KW`, `_COMPILES_KWS`, `_HEADER_KWS`, and `_HAS_REQUIRED_KW` define the Meson DSL keyword contracts for many compiler methods.
- `CompilerHolder` wraps a concrete `Compiler` and exposes methods including `version`, `cmd_array`, `alignment`, `run`, `get_id`, `get_linker_id`, `symbols_have_underscore_prefix`, member/type/function/header checks, `compute_int`, `sizeof`, `get_define`, `has_define`, `compiles`, `links`, `find_library`, compiler/linker argument probing, function attribute probing, `get_argument_syntax`, and `preprocess`.
- `_determine_args()` builds compiler arguments from include directories, builtin compiler and standard options, optional link options, `werror`, and user-supplied `args`.
- `_determine_dependencies()` flattens internal dependencies to leaf external dependencies and prepares dependency log text.
- `notfound_library()` creates a silent not-found `ExternalLibrary`.
- `preprocess_uid` tracks per-subdirectory generated preprocessor target names.

## Control Flow

Most public methods follow a common pattern: decorators validate positional and keyword types, `extract_required_kwarg()` handles disabled features and `required` behavior where applicable, helper methods derive extra args and dependencies, the held compiler performs the real probe, and the wrapper logs a colored result. If `required` is true and a probe fails, the method raises `InterpreterException` or `MesonException`; otherwise it returns false, an empty string/list, a not-found library, or the probe result.

Compile and link tests accept either code strings or `mesonlib.File` objects. File inputs are registered through `interpreter.add_build_def_file()` and converted to absolute file objects relative to source/build directories. `links()` has extra suffix handling: if the test source suffix belongs to another configured language, it can pass that language's compiler to the link check.

`find_library()` first honors disabled features, optionally verifies required headers through `_has_header_impl()`, extracts search directories, decides static/shared preference using the `static` kwarg and `prefer_static` option, asks the compiler to find linker arguments, and wraps the result as `ExternalLibrary`.

Argument and function-attribute methods share `_has_argument_impl()` and `_has_function_attribute_impl()`. The `get_supported_*` and `first_supported_*` variants iterate over candidate arguments or attributes and return only the supported subset or first match.

`preprocess()` converts input sources to file/build output objects, records feature-use warnings for generated sources or repeated use, creates a `build.CompileTarget` using the compiler's preprocessor, registers it with the interpreter, and returns `CustomTargetIndex` objects for the generated outputs.

## Dependencies

The file depends on Meson build model classes (`build`), dependency classes (`dependencies`), logging (`mlog`), Meson utilities (`mesonlib`), compiler metadata (`SUFFIX_TO_LANG`, `RunResult`, `CompileCheckMode`), interpreter base classes and decorators (`ObjectHolder`, `InterpreterObject`, `typed_kwargs`, `typed_pos_args`, `KwargInfo`, `ContainerTypeInfo`), option keys, and interpreter object/type-checking helpers (`extract_required_kwarg`, `extract_search_dirs`, `INCLUDE_DIRECTORIES`, `REQUIRED_KW`, `in_set_validator`, `NoneType`). The actual compiler work is delegated to the held `Compiler` object.

## Integration Points

`CompilerHolder` is instantiated by the interpreter when a `Compiler` object is exposed to build definitions. It uses interpreter services for include-dir extraction, source string conversion, build definition file tracking, target registration, backend private directory calculation, current subproject/node context, and compiler tables in `coredata`.

The file integrates with dependency handling through `dependencies.get_leaf_external_dependencies()`, `InternalDependency`, `ExternalLibrary`, and dependency-provided compile/link args consumed by compiler checks. It also integrates with Meson's feature tracking through `FeatureNew`, `FeatureNewKwargs`, and required-feature extraction, so user-visible DSL compatibility warnings are emitted at the wrapper layer.

`preprocess()` is a build graph integration point because it converts a compiler operation into a `CompileTarget` and exposes outputs as target indexes that other targets can consume.

## Risks

The wrapper has many methods with similar but not identical semantics. Regressions can arise if `required`, disabled feature handling, dependency flattening, or builtin argument inclusion differs between compile, link, header, and run checks. `no_builtin_args` and `werror` can materially change probe outcomes, so `_determine_args()` changes have wide impact.

Cross-compilation is sensitive: some checks use `compile_only=self.compiler.is_cross`, `run()` may fail when host binaries cannot run, and `links()` may select another compiler based on suffix. File handling is also risky because built files, generated sources, source-relative paths, and build-relative paths each have different compatibility warnings.

`find_library()` combines library search with optional header checks and static/shared preference, so false positives or false negatives can propagate into dependency objects. `preprocess_uid` is class-level state keyed by subdir; changes around naming or registration can affect repeated preprocess calls and target uniqueness.

## Test and Build Signals

Relevant signals include Meson interpreter tests for every exposed compiler method, especially required/optional behavior, disabled feature behavior, cached checks, and log messages. Build tests should cover string code and file inputs, generated sources, cross builds, unknown suffixes, dependency kwargs, include directories, `no_builtin_args`, `werror`, header-gated library lookup, static/shared library preferences, and `compiler.preprocess()` target outputs. Static type validation is also meaningful because decorators and typed kwargs enforce much of the public DSL contract.
