# Research: sources/meson/mesonbuild/interpreterbase/helpers.py

## Purpose
`helpers.py` contains shared interpreter utility functions for argument flattening, second-level holder resolution, keyword-name resolution, user-facing stringification, and feature-option values.

## Important APIs/Data Structures
- `flatten()` recursively flattens nested lists and `StringNode` values into a positional argument list.
- `resolve_second_level_holders()` replaces nested `SecondLevelHolder` values with their default objects.
- `default_resolve_key()` resolves keyword argument AST keys and rejects invalid key syntax.
- `stringifyUserArguments()` converts primitive/list/dict/feature values into Meson-style strings.
- `FeatureValue` enumerates `enabled`, `disabled`, and `auto`.
- `Feature` is a holdable object representing a named feature option and exposes state conversion helpers.

## Control Flow
The interpreter and decorators call `flatten()` and `resolve_second_level_holders()` before invoking most functions and methods. Stringification recurses through lists and dictionaries, quotes nested strings when requested, and emits a feature notice when feature options are stringified.

`Feature` instances are immutable-style dataclass values: `with_value()` returns `self` when unchanged or a new `Feature` otherwise.

## Dependencies
- `mesonlib`, `mparser`, `HoldableObject`, and interpreter exceptions.
- `FeatureNew` is imported lazily inside `stringifyUserArguments()` to avoid circular imports.

## Integration Points
- `InterpreterObject.method_call()` and `InterpreterBase.function_call()` rely on flattening and second-level holder resolution unless opted out.
- `StringHolder.format()` and f-string evaluation use `stringifyUserArguments()`.
- Type-checking `REQUIRED_KW` and other feature-option-aware code accept `Feature`.

## Risks
- Default flattening can change nested-array semantics unless methods use `noArgsFlattening`.
- `resolve_second_level_holders()` recursively rewrites containers, which may hide wrapper identity from implementations.
- `stringifyUserArguments()` rejects unsupported objects and can turn feature options into version-gated behavior.

## Test/Build Signals
- Unit tests should cover nested list flattening, `StringNode` handling, second-level holder resolution in lists/dicts, invalid keyword keys, stringification of all supported types, unsupported type errors, and feature value conversions.
