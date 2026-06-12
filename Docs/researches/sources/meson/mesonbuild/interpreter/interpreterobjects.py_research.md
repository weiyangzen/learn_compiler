# Research: sources/meson/mesonbuild/interpreter/interpreterobjects.py

## Purpose

`interpreterobjects.py` defines the interpreter-facing objects and holders that expose Meson build model values back to Meson DSL code. Where `interpreter.py` creates or resolves objects, this file defines the methods users can call on those returned objects, such as `dependency.found()`, `program.full_path()`, `configuration_data.set()`, `target.extract_objects()`, `subproject.get_variable()`, and `generator.process()`.

The file also contains shared helper functions for common keyword handling and a few concrete runtime objects, most notably `RunProcess` for `run_command()` results and `Test` for registered tests and benchmarks.

## Important APIs/Data Structures

- `extract_required_kwarg()` normalizes the common `required` keyword, including `Feature` option handling. It returns whether an operation is disabled, whether it is required, and which feature disabled it.
- `extract_search_dirs()` validates `dirs` keyword values for program lookup, requiring absolute paths except for tolerated Windows slash-root oddities.
- `FeatureOptionHolder` exposes feature option methods: `enabled()`, `disabled()`, `allowed()`, `auto()`, `require()`, `disable_if()`, `enable_if()`, `disable_auto_if()`, and `enable_auto_if()`.
- `RunProcess` runs a command at configuration time and exposes `returncode()`, `stdout()`, and `stderr()`.
- `EnvironmentVariablesHolder` mutates `mesonlib.EnvironmentVariables` through `set()`, `unset()`, `append()`, and `prepend()`.
- `ConfigurationDataHolder` mutates and reads `build.ConfigurationData`, enforcing immutability after use by `configure_file()`.
- `DependencyHolder` exposes dependency metadata and transformations including `found()`, `version()`, `name()`, `get_variable()`, `partial_dependency()`, `as_system()`, `as_link_whole()`, `as_static()`, and `as_shared()`.
- `ProgramHolder` exposes program discovery results through `found()`, `full_path()`, deprecated `path()`, `cmd_array()`, and `version()`.
- `ExternalLibraryHolder`, `MachineHolder`, `FileHolder`, and several pass-through install/data holders expose build model objects through the generic holder system.
- `Test` and `Doctest` store registered test metadata in a backend-friendly shape.
- `SubprojectHolder` represents enabled or disabled subprojects and exposes `found()` and `get_variable()`.
- `ModuleObjectHolder` and `MutableModuleObjectHolder` dispatch methods on extension module objects and process module-returned build objects.
- `BuildTargetHolder` and subclasses expose target methods such as `found()`, `private_dir_include()`, `full_path()`, `outdir()`, `extract_objects()`, `extract_all_objects()`, `name()`, and Vala output accessors.
- `BothLibrariesHolder`, `CustomTargetIndexHolder`, `_CustomTargetHolder`, and `GeneratorHolder` add specialized behavior for paired libraries, custom target indexing/listing, and generated-list creation.

## Control Flow

Holder objects are constructed by the interpreter's holder map when raw Meson objects are returned from functions or methods. The holder stores the raw object in `held_object` and the active interpreter in `interpreter`, then exposes selected methods through `@InterpreterObject.method` decorators.

Method calls are usually guarded by `noPosargs`, `noKwargs`, `typed_pos_args`, and `typed_kwargs`. These decorators validate the DSL call before the method body touches the underlying object. Feature decorators such as `FeatureNew` and `FeatureDeprecated` record compatibility information for methods or argument forms.

`RunProcess` is created with a resolved `Program`, arguments, environment, source/build paths, and capture/check flags. It builds Meson-specific environment variables, chooses the working directory, spawns the process, drains stdout and stderr concurrently with threads, optionally mirrors output to the console, logs captured output, raises on failed checked commands, and stores return code and decoded streams.

Mutable holders operate directly on held objects. `EnvironmentVariablesHolder` changes environment operations in place. `ConfigurationDataHolder` writes values until the configuration data has been marked used, after which setters raise. Its read methods provide defaults or raise when keys are absent.

Dependency and program holders are mostly adapters over dependency/program APIs. They add interpreter-facing validation, feature checks, not-found handling, and compatibility wrappers while delegating actual values to `Dependency`, `InternalDependency`, `ExternalLibrary`, or `Program` objects.

`SubprojectHolder` is a hybrid state object and DSL object. A disabled subproject stores `NullSubprojectInterpreter`; `found()` checks for that sentinel, and `get_variable()` either reads the child interpreter's variables, returns a holderified fallback, or raises.

`ModuleObjectHolder.method_call()` is the dynamic module dispatch path. It looks up the module method, flattens arguments and resolves holders unless the method opted out, blocks module method calls before `project()` has activated the project name, builds a fresh `ModuleState`, updates legacy extension modules to the current interpreter, invokes the method, and integrates any `ModuleReturnValue.new_objects`.

Target holders defer backend-specific paths to `self.interpreter.backend`. Object extraction validates subproject ownership and accounts for unity builds. Both-library holders return shallow copies of the shared or static library with the cross-reference removed so callers can use one side independently.

## Dependencies

The file depends on `mesonlib` for `File`, `HoldableObject`, `EnvironmentVariables`, list conversion, and exceptions; `build` for all build graph object classes; `mlog` for warnings and debug output; module classes and `ModuleReturnValue` for extension module dispatch; `TestProtocol` for test protocol normalization; `interpreterbase` for the holder hierarchy, decorators, operators, flattening, feature checks, and exceptions; dependency classes for dependency holders; and `Program` for program holders.

It imports keyword definitions from `interpreter.type_checking`, especially environment and pkg-config keyword helpers. Type-only imports connect this file back to `Interpreter`, keyword typed dicts, CMake interpreter state, machine info, include type, subproject names, and feature-check base classes.

Standard-library dependencies are used for concrete behavior: `subprocess`, `threading`, `sys`, and `shlex` for command execution; `copy` for mutable holder copying; `textwrap` for warning strings; and `Path`/`PurePath` for path normalization.

## Integration Points

The primary integration point is the holder map built by `interpreter.py`. Raw objects returned by interpreter functions become instances of these holder classes, which defines the public method surface available inside Meson build files.

`RunProcess` is integrated with `Interpreter.run_command_impl()` and `configure_file(command:)`; it receives fully resolved command inputs from the interpreter and returns a DSL-visible object for exit status and output streams.

`ConfigurationDataHolder` integrates with `configure_file(configuration:)` through the `used` flag on `build.ConfigurationData`. Once the interpreter consumes configuration data, later mutation through the holder is rejected.

`DependencyHolder` and `ExternalLibraryHolder` integrate with dependency resolution from `interpreter.py`, `DependencyFallbacksHolder`, and `declare_dependency()`. Their transformation methods create new dependency objects that later build targets can consume.

`ProgramHolder` depends on backend target filename resolution when a program is a non-runnable local program backed by a target. That makes backend availability important for methods such as `full_path()` and `cmd_array()`.

`Test` instances are appended to `build.tests` or `build.benchmarks` by the interpreter and later consumed by backends. The constructor filters unsupported generated-list dependencies and normalizes local program dependencies to real build targets when possible.

`SubprojectHolder` is stored in the parent interpreter's subproject map and returned by `subproject()`. It is also used in summaries and fallback behavior to report found/disabled status and retrieve exported variables.

`GeneratorHolder.process()` integrates DSL generator objects with `build.GeneratedList`, forwarding current subdir, preserved path base, extra args, environment, and extra dependencies into the build layer.

## Risks

Holder methods define Meson's public object API. Changing method names, return types, feature gates, or error behavior can break build files even when lower-level build objects remain unchanged.

`RunProcess` executes external commands during configuration. Its environment setup, working directory, capture behavior, check behavior, and threaded pipe draining must remain stable to avoid deadlocks, missing output, or incorrect reconfiguration behavior.

Mutable holders need careful copy semantics. They intentionally avoid copying the interpreter while copying the held object; mistakes here could either share mutable data unexpectedly or duplicate interpreter state that should remain single-owner.

`ConfigurationDataHolder` relies on `build.ConfigurationData.used` to prevent mutation after consumption. If callers forget to mark configuration data used, later DSL mutations can silently change assumptions after output generation.

`ModuleObjectHolder.method_call()` bridges extension modules into the interpreter. Incorrect flattening, holder resolving, current-interpreter assignment, or `ModuleReturnValue` processing can break modules or cause returned targets/install data/tests to be dropped.

Target holders depend on backend path APIs. Calling path methods before a backend exists, or changing backend method contracts, can cause runtime failures in otherwise valid DSL object method calls.

Subproject variable access returns holderified fallbacks and unholdered real values. Type and holder behavior here is subtle because it crosses interpreter instances and must preserve DSL expectations without exposing raw internal holders incorrectly.

## Test/Build Signals

Object API tests should cover every exposed holder method with valid and invalid arguments, including no-arg enforcement, typed kwarg enforcement, feature-new/deprecated paths, and expected return types.

Command execution tests should verify `RunProcess.returncode()`, `stdout()`, and `stderr()` for successful commands, failed checked commands, capture disabled, console output enabled, environment variable injection, and `in_builddir` working-directory behavior.

Configuration data tests should check `set()`, `set_quoted()`, `set10()`, `get()`, `get_unquoted()`, `keys()`, `merge_from()`, and mutation rejection after the data is used by configuration output.

Dependency and program tests should exercise found and not-found objects, pkg-config/config-tool compatibility methods, `get_variable()` defaults and provider-specific keywords, include type conversion, static/shared/link-whole transformations, local target-backed programs, command arrays, and version fallback to `unknown`.

Subproject tests should verify disabled-subproject `found()` and `get_variable()` failures, successful variable retrieval from a child interpreter, fallback return behavior, and holderification of fallback values.

Target holder tests should cover backend-resolved paths, private include directories, object extraction with same-subproject enforcement, recursive `extract_all_objects()`, both-library side extraction, custom target indexing bounds, `to_list()`, generated list processing, and Vala output accessor errors when outputs do not exist.

Module integration tests should confirm that module methods cannot run during project declaration, that current interpreter state is used for legacy modules, and that `ModuleReturnValue.new_objects` are processed into the build graph.
