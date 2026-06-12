# Research: sources/meson/mesonbuild/interpreter/interpreter.py

## Purpose

`interpreter.py` implements Meson's main build-file interpreter. It connects parsed Meson DSL calls to the build model by registering top-level functions such as `project()`, `executable()`, `dependency()`, `subproject()`, `custom_target()`, `configure_file()`, `test()`, and install helpers. The file is responsible for validating user input, resolving project and subproject context, detecting languages and tools, creating `build.*` objects, and appending those objects to the shared `build.Build` graph.

The interpreter also owns high-level configuration behavior: project metadata, default options, backend selection, compiler discovery, summary output, feature-version reporting, sandbox checks for source paths, and conversion from DSL-facing keyword arguments to lower-level build-layer keyword dictionaries.

## Important APIs/Data Structures

- `InterpreterRuleRelaxation` is an enum for controlled rule relaxations used by generated or mixed build descriptions, currently allowing build-dir file references and Cargo-generated subdir handling.
- `Summary` stores formatted summary sections per project or subproject, including boolean formatting, list separators, and terminal-width-aware output.
- `Interpreter` extends `InterpreterBase` and `HoldableObject`. It is the central stateful object for one project or subproject interpretation run.
- `build_func_dict()` registers Meson DSL function names in `self.funcs`, mapping them to `func_*` methods.
- `build_holder_map()` registers exact and bounded holder mappings so returned `build`, `dependencies`, `Program`, `Feature`, compiler, module, and primitive objects become DSL-visible holders.
- `process_new_values()` accepts objects returned by modules and integrates targets, install scripts, data, symlinks, tests, and internal dependency-generated objects into the build graph.
- `func_project()` initializes project identity, options, backend, wrap resolver, Cargo lock support, license metadata, project version, compilers, and standard library dependencies.
- `func_subproject()` and `do_subproject()` resolve and execute Meson, CMake, or Cargo subprojects, returning `SubprojectHolder` objects.
- `find_program_impl()` and `func_find_program()` implement tool lookup with overrides, machine files, source-relative lookup, fallback subprojects, version checks, and required/feature-option semantics.
- `func_dependency()` delegates dependency resolution to `DependencyFallbacksHolder`, handles fallbacks, not-found messages, feature checks, include type conversion, and disabled feature options.
- `build_target()`, `build_library()`, and `build_both_libraries()` create executable, library, module, JAR, and both-library build targets, then register them with `add_target()`.
- `source_strings_to_files()`, `validate_within_subproject()`, `validate_forbidden_targets()`, and `validate_build_subdir()` are core validation gates for source paths and target names.

## Control Flow

Construction starts by loading or receiving an AST, validating it, installing the `meson` builtin, building the function and holder maps, setting initial interpreter state, parsing the `project()` call, and redetecting machine information. The actual interpretation later proceeds through `run()`, inherited from `InterpreterBase`, which evaluates the AST and then prints target counts, feature reports, extra warnings, and summaries for the root project.

The `project()` path is the interpreter's setup spine. It validates languages and Meson version, loads option files, initializes top-level or subproject options, activates Visual Studio environment setup when needed, chooses the backend, records project metadata and licenses, configures wrap resolution, records the project in `self.build.projects`, and detects compilers for host and build machines.

Most DSL calls follow a typed-decorator pattern. `typed_pos_args()` and `typed_kwargs()` validate and normalize inputs before the function body runs. The body then performs semantic checks that depend on state, converts DSL objects to build-layer objects, mutates `self.build`, and returns a holdable object for DSL use.

Subproject flow starts in `do_subproject()`: required and feature-option handling can immediately create a disabled subproject, then name/path rules and recursion checks run, the wrap resolver chooses a method, and a method-specific handler executes Meson, CMake-generated Meson AST, or Cargo-generated AST. Successful subprojects share selected parent state such as holder maps, modules, summaries, and program overrides, then merge build definitions and build graph changes back into the parent.

Target flow starts with `func_executable()`, `func_static_lib()`, `func_shared_lib()`, `func_library()`, `func_both_lib()`, `func_shared_module()`, `func_jar()`, or `func_build_target()`. These dispatch into `build_target()` or both-library helpers. `build_target()` combines positional and keyword sources, rejects or warns about legacy source forms, resolves strings to `File` objects, folds `StructuredSources`, converts kwargs to build-layer dictionaries, constructs the appropriate `build.BuildTarget`, calls `add_target()`, and freezes project arguments.

Generated and custom-output flow is split between `func_custom_target()`, `func_generator()`, `func_vcs_tag()`, and `func_configure_file()`. These functions validate command/output substitutions, input and install constraints, depfiles, command execution rules, and build subdirectories before creating `build.CustomTarget`, `build.Generator`, or built `File` results.

Test and install flow appends directly to build collections. `func_test()` and `func_benchmark()` create `Test` objects through `make_test()` and append them to `self.build.tests` or `self.build.benchmarks`. Install functions create `build.Headers`, `build.Man`, `build.EmptyDir`, `build.SymlinkData`, `build.Data`, or `build.InstallDir` and append them to the corresponding build lists.

## Dependencies

The file depends heavily on sibling Meson modules: `mparser` for AST nodes, `environment` for build-file naming and environment data, `coredata` and `options` for options, `build` for build graph classes, `compilers` for compiler detection and language handling, `dependencies` and `DependencyFallbacksHolder` for dependency resolution, `programs` for external/local programs, `wrap` for subproject resolution, `mesonlib` for path utilities and common exceptions, and `interpreterbase` for decorators, holders, feature checks, and base evaluation behavior.

It imports `interpreterobjects` as `OBJ` to expose returned objects through holders, `compiler` interpreter objects for compiler holders, `MesonMain` for the builtin `meson` object, and `type_checking` keyword definitions to keep all top-level function signatures consistent.

Standard-library dependencies include path, filesystem, import, collection, regular-expression, UUID, terminal, and typing utilities. Some heavy dependencies are imported lazily inside specific paths, such as CMake interpretation, Cargo interpretation, backend selection, VCS AST printing, and pkg-config override handling.

## Integration Points

The most important integration point is `build.Build`: nearly every meaningful DSL call mutates `self.build` by adding targets, tests, benchmarks, install data, project metadata, global/project args, standard libraries, searched programs, modules, or generated install scripts.

The interpreter integrates with the backend through `set_backend()`, backend-specific target path queries through holder objects, target registration constraints in `add_target()`, and backend feature flags such as disabling thin archives for CUDA on compatible backends.

It integrates with compiler detection through `add_languages_for()`, which updates `self.compilers`, `coredata.compilers`, linker state, static linker availability, and machine descriptions. Build targets later trigger missing-language detection and compiler post-processing.

It integrates with dependency fallback and wrap resolution through `func_dependency()`, `find_program_impl()`, and `do_subproject()`. A dependency or program lookup can force a subproject execution, and a subproject can then provide overrides consumed by the parent.

It integrates with module objects through `func_import()` and `process_new_values()`. Module method return values can introduce new targets, install artifacts, tests, or scripts, but modules are forbidden from returning raw `ObjectHolder` instances.

It integrates with configuration-time command execution through `func_run_command()` and `run_command_impl()`, which create `RunProcess` objects and add command inputs to `build_def_files` so reconfiguration can be triggered when inputs change.

## Risks

This file has a large behavioral surface. Small changes to validation or conversion code can affect many public Meson DSL functions and can easily become compatibility changes rather than local refactors.

The build graph is mutated in many places. Missing an `add_target()`, `build_def_files`, install list append, or `project_args_frozen` transition can produce configured builds that look valid but generate incomplete backend data.

Subproject handling shares selected mutable state between parent and child interpreters. Changes around `subprojects`, `modules`, holder maps, summaries, or find-program overrides can leak state incorrectly, break fallback lookup, or make failures partially mutate parent state.

Path validation is security- and reproducibility-sensitive. `validate_within_subproject()`, `source_strings_to_files()`, include directory validation, and build-subdir validation enforce the sandbox model; relaxing them can allow nested subproject access, build-directory assumptions, or source-tree layout coupling.

Feature gating is part of public compatibility. Many paths call `FeatureNew`, `FeatureDeprecated`, or `FeatureBroken`; removing or moving these checks changes the warnings and errors projects rely on when declaring `meson_version`.

Command execution at configure time is inherently risky. `run_command_impl()` must reject compiled targets that cannot run during configuration, track input files for reconfigure, respect capture/check behavior, and keep environment variables stable.

## Test/Build Signals

Strong build signals include configuring representative projects that exercise `project()`, language detection, executable and library targets, `both_libraries()`, `custom_target()`, `configure_file()`, tests, install data, subdirectories, and subprojects.

Negative signals should cover duplicate targets, reserved target names, invalid subproject names, recursive subprojects, invalid source paths, build subdirectories that exist in the source tree, missing required programs/dependencies, invalid install combinations, and conflicting `configure_file()` actions.

Dependency and program tests should verify fallback subproject behavior, version checks, disabled feature options, not-found messages, include type conversion, program overrides, and the rule that previously searched programs cannot later be overridden.

Subproject tests should include Meson subprojects and, when the surrounding test environment supports them, CMake and Cargo conversion paths. Important assertions are state merging, summary output, version requirements, build definition propagation, and disabled optional subprojects.

Configuration-time tests should assert that `run_command()` and `configure_file(command:)` add relevant files to build definitions, honor `check`, `capture`, `console`, depfile parsing, and reject compiled executables during configuration.

Target tests should validate the converted build-layer kwargs for executables, static/shared/shared-module libraries, JARs, Rust crate-type handling, Android executable conversion, structured source conflicts, object handling, standard library dependency injection, and project-argument freezing after first target declaration.
