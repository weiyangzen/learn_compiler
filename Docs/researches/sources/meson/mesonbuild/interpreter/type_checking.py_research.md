# Research: sources/meson/mesonbuild/interpreter/type_checking.py

## Purpose
`type_checking.py` defines the runtime keyword validation and conversion layer for Meson interpreter functions. It exports reusable `KwargInfo` objects, validator/convertor helpers, and keyword lists for targets, dependencies, tests, custom targets, environment handling, install rules, and language-specific arguments.

## Important APIs/Data Structures
- `NoneType` is the shared runtime type marker for optional keyword values.
- Validator/convertor helpers include `in_set_validator()`, `_language_validator()`, `_install_mode_validator()`, `_env_validator()`, `_output_validator()`, `_override_options_convertor()`, `_default_options_convertor()`, link validators, PCH validators, Darwin/version validators, and dependency method conversion.
- Common `KwargInfo`s include `NATIVE_KW`, `LANGUAGE_KW`, `INSTALL_MODE_KW`, `REQUIRED_KW`, `DISABLER_KW`, `ENV_KW`, `DEPENDS_KW`, `COMMAND_KW`, `OVERRIDE_OPTIONS_KW`, `MULTI_OUTPUT_KW`, `OUTPUT_KW`, `LINK_WITH_KW`, `LINK_WHOLE_KW`, and `DEPENDENCIES_KW`.
- Aggregated keyword lists include `TEST_KWS`, `EXECUTABLE_KWS`, `STATIC_LIB_KWS`, `SHARED_LIB_KWS`, `SHARED_MOD_KWS`, `JAR_KWS`, `LIBRARY_KWS`, `BUILD_TARGET_KWS`, and `DEPENDENCY_KWS`.

## Control Flow
Interpreter functions decorate their implementations with `typed_kwargs()` using the `KwargInfo` objects from this module. At call time, those decorators type-check values, listify scalars, fill defaults, emit feature warnings, run validators, and apply convertors. This module supplies the policy; `decorators.py` supplies the execution engine.

Many helpers normalize DSL-friendly forms into internal forms: environment strings and dicts become `EnvironmentVariables`, option strings become key/value dictionaries, install modes become `FileMode`, dependency methods become `DependencyMethods`, and Darwin versions become optional string tuples.

## Dependencies
- Compiler language sets and object-file helpers from `mesonbuild.compilers`.
- Build graph classes from `mesonbuild.build`.
- Dependency classes and enums from `mesonbuild.dependencies`.
- `KwargInfo`, `ContainerTypeInfo`, and feature warning classes from `interpreterbase.decorators`.
- `mesonlib` helpers for files, modes, machines, path checks, listification, and environment variables.
- Programs and external programs from `mesonbuild.programs`.

## Integration Points
- Public DSL APIs import these `KwargInfo` definitions to enforce consistent keyword contracts.
- `kwargs.py` provides the static `TypedDict` mirror of the normalized dictionaries produced here.
- Build target construction, dependency lookup, test setup, custom targets, configure-file handling, and install functions all rely on this module for front-door validation.

## Risks
- This file is a high-churn compatibility surface: feature gates, deprecations, and broken-feature compatibility entries must match documented Meson behavior.
- Validators sometimes accept legacy values and convert them to defaults, which can preserve old projects but hide user mistakes.
- Container validation is shallow and type-oriented; later semantic checks still need to validate linkability, generated-file constraints, install directory semantics, and language-specific rules.
- Large aggregated keyword lists can accidentally include a keyword in the wrong target family.

## Test/Build Signals
- Unit and integration tests for each Meson DSL function should exercise valid values, invalid types, validator error messages, feature warnings, default conversion, and deprecated values.
- Target tests should cover executable/library/jar/build_target keyword matrices.
- Dependency tests should cover method conversion, fallback/static/native options, include type, and deprecated config-tool aliases.
- Static typing should compare this runtime layer with the `TypedDict` shapes in `kwargs.py`.
