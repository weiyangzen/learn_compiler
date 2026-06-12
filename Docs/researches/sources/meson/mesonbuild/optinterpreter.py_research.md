# Research: sources/meson/mesonbuild/optinterpreter.py

## Purpose

This file parses `meson_options.txt` option definitions into Meson `UserOption` objects. It restricts option files to `option()` calls with literal-like arguments, validates option names and keyword schemas, handles feature/deprecation warnings, and stores parsed project options keyed by subproject-aware `OptionKey` objects.

## Important APIs/Data Structures

- `OptionException` reports option-file-specific errors.
- `OptionInterpreter` owns the parsed `options` dictionary, current subproject, `OptionStore`, and parser dispatch table.
- `process()` reads UTF-8 source, parses it with `mparser.Parser`, and evaluates every top-level statement.
- `reduce_single()` converts AST nodes into Python literals for strings, booleans, numbers, arrays, dictionaries, negative numbers, boolean negation, and string concatenation.
- `reduce_arguments()` validates positional/keyword ordering and reduces argument nodes.
- `func_option()` validates `option()` calls and dispatches to type-specific parsers.
- `string_parser()`, `boolean_parser()`, `combo_parser()`, `integer_parser()`, `string_array_parser()`, and `feature_parser()` construct concrete `UserOption` subclasses.

## Control Flow

`process()` reads the option file, parses it into a `CodeBlockNode`, and walks each line. Each top-level node must be a `FunctionNode` named `option`; anything else raises `OptionException`. Arguments are reduced from AST to plain values before schema validation through `typed_pos_args` and `typed_kwargs`.

`func_option()` checks option-name characters, converts the raw name to an `OptionKey` for the current subproject, rejects reserved names through `OptionStore.is_reserved_name()`, picks the parser from the `type` kwarg, and removes common kwargs before invoking the type-specific parser. Duplicate keys are accepted with a deprecation warning and overwritten in `self.options`.

Type parsers then construct `options.User*Option` instances, applying defaults such as first combo choice, `auto` feature value, and choices as the default array value when no array value is specified.

## Dependencies

This file depends on `options` and `OptionKey` for option object construction, `mesonlib` for Meson exceptions, `mparser` for AST nodes, `mlog` for deprecation messages, and interpreterbase typing/validation helpers including `FeatureNew`, `FeatureDeprecated`, `typed_pos_args`, `typed_kwargs`, `ContainerTypeInfo`, `KwargInfo`, `NoneType`, and `in_set_validator`.

## Integration Points

Meson setup and subproject processing use this interpreter to load project-defined options before adding them to `OptionStore`. Parsed options interact with reserved builtin/compiler/base/module option names from `options.py`. Feature/deprecation tracking feeds Meson's warning machinery for language features added to option files.

## Risks

- `reduce_single()` intentionally accepts only a small expression subset; expanding it can make option files less static and harder to validate.
- Reserved-name handling must stay aligned with builtin, compiler, backend, and base options.
- Deprecated string representations for booleans, integers, and arrays require compatibility behavior while still warning.
- The `yield` and `deprecated` metadata influences subproject option inheritance and command-line behavior downstream.
- Duplicate option definitions currently warn rather than error, so consumers see the last definition.

## Test/Build Signals

Useful signals include parser tests for every option type, invalid top-level statements, invalid keyword order, malformed Unicode, duplicate names, reserved names, bad choices/min/max values, deprecation metadata forms, feature option defaults, array value compatibility, negative numbers, `not`, string concatenation, and subproject option key generation.
