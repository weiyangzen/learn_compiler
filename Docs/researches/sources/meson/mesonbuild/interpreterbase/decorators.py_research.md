# Research: sources/meson/mesonbuild/interpreterbase/decorators.py

## Purpose
`decorators.py` provides Meson's runtime validation and feature-gating decorators. It checks positional arguments, keyword arguments, operator operands, disabler behavior, holder returns, and version-based feature usage for interpreter functions, object methods, modules, and option handlers.

## Important APIs/Data Structures
- `get_callee_args()` extracts current AST node, args, kwargs, and subproject from several call signatures.
- `noPosargs`, `noKwargs`, `noArgsFlattening`, `noSecondLevelHolderResolving`, `unholder_return`, and `disablerIfNotFound` are behavior modifiers.
- `typed_operator()` validates one operator operand.
- `typed_pos_args()` validates fixed, optional, or variadic positional argument lists and rewrites them into typed tuples.
- `ContainerTypeInfo` describes typed list/dict keyword containers.
- `KwargInfo` describes a keyword's name, type, default, validator, convertor, feature gates, deprecations, and compatibility behavior.
- `typed_kwargs()` applies `KwargInfo` definitions to runtime keyword dictionaries.
- `FeatureCheckBase`, `FeatureNew`, `FeatureDeprecated`, `FeatureBroken`, `FeatureNewKwargs`, and `FeatureDeprecatedKwargs` record and emit feature diagnostics.

## Control Flow
Decorated functions are wrapped so validation runs before implementation code. Positional wrappers count arguments, enforce types, and convert lists to tuples matching implementation annotations. Keyword wrappers reject unknown keys unless allowed, fill defaults, shallow-copy container defaults, listify values, run validators, emit feature changes, apply convertors, and finally call the target function.

Feature checks compare the current project's declared Meson version with a feature version. Uses are registered per subproject/version/location to avoid duplicate warnings, and `report()` emits aggregated notices or warnings.

## Dependencies
- `coredata`, `mesonlib`, and `mlog` for version comparison, diagnostics, container utilities, and logging.
- `Disabler`, `InvalidArguments`, `InterpreterException`, and `_unholder`.
- Python `functools`, `abc`, `itertools`, `copy`, and typing helpers.

## Integration Points
- `type_checking.py` builds most public `KwargInfo` collections consumed by these decorators.
- `mesonmain.py`, primitive holders, modules, option interpreter, and the main interpreter use these decorators for public DSL APIs.
- Feature warnings integrate with global Meson version tracking in `mesonlib.project_meson_versions`.

## Risks
- Defaults must pass their own type checks; a bad `KwargInfo` can assert during user calls.
- `listify` and shallow-copy behavior can alter value shape before implementation code sees it.
- `as_default` compatibility paths intentionally accept broken legacy values and require careful feature messaging.
- Feature registries are class-level state and must be managed correctly across subprojects/tests.
- Error messages depend on accurate `get_callee_args()` extraction for each supported callee shape.

## Test/Build Signals
- Decorator unit tests should cover positional arity, optional and varargs rewriting, keyword defaults, unknown keyword errors, container validation, validators, convertors, deprecated/since values, and feature registry reporting.
- Meson DSL integration tests should verify user-facing error messages and feature warnings from decorated APIs.
