# Research: sources/meson/mesonbuild/dependencies/base.py

## Purpose
This file defines the core dependency model used by Meson. It provides abstract dependency behavior, internal and external dependency classes, missing-compiler handling, library wrappers, method enumeration, utility filters, and dependency candidate instantiation.

## Important APIs and Data Structures
`DependencyMethods` enumerates detection mechanisms including pkg-config, CMake, builtin, system, framework, sysconfig, config-tool, and DUB. `Dependency` stores found state, version, language, compile/link args, raw link args, sources, include type, external subdependencies, D features, feature checks, and Meson variables. `InternalDependency` represents build targets and generated sources within the project. `ExternalDependency` is the base for discovered dependencies and owns requirement/static/native/compiler state. `NotFoundDependency`, `ExternalLibrary`, `SystemDependency`, `BuiltinDependency`, `MissingCompiler`, and `DependencyCandidate` round out the model.

## Control Flow
Dependency objects are initialized with a unique ID for equality. `get_compile_args()` rewrites include flags when `include_type` is `system` or `non-system`. Recursive helpers gather compile/link args from `ext_deps`. `ExternalDependency.__init__()` resolves static preference, lib type, machine choice, and a usable compiler through `detect_compiler()`. `_check_version()` validates discovered versions and raises for required mismatches. `DependencyCandidate.__call__()` injects stored environment/kwargs and optional module lists before constructing a dependency.

## Dependencies
The file depends on `copy`, `dataclasses`, `os`, `collections`, `itertools`, `uuid`, `Enum`, `mlog`, `mesonlib`, `clib_langs`, `LibType`, `MachineChoice`, `MesonException`, `HoldableObject`, `version_compare_many`, and `OptionKey`.

## Integration Points
All concrete dependency implementations in this subset inherit from these classes: Boost, CMake, Coarray, ConfigTool, and CUDA. `detect.py` uses `DependencyCandidate`, `DependencyMethods`, `NotFoundDependency`, and `ExternalDependency` to build and run candidates. Compilers call dependency methods to collect compile/link args for build targets and checks.

## Risks
`MissingCompiler` converts most attribute access into `DependencyException`, so code that assumes normal compiler methods may fail late. `get_leaf_external_dependencies()` rejects built dependencies and non-dependencies, which is important when flattening dependencies for external-only consumers. Include flag rewriting is string-prefix based and may miss compiler-specific include syntaxes. `process_method_kw()` must be updated when new methods are supported by a dependency.

## Test and Build Signals
Signals include correct `include_type` conversion, recursive compile/link arg collection, partial dependency filtering, version requirement failure messages, static/shared conversion for internal dependencies, and compiler detection with explicit or implicit language. Candidate tests should verify module injection and failure before arguments are set.
