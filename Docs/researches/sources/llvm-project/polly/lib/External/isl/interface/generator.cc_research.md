# Research: sources/llvm-project/polly/lib/External/isl/interface/generator.cc

## Purpose

`generator.cc` implements the language-neutral extraction model for isl interface generation. It converts Clang declarations into `isl_class` records with constructors, methods, subclass metadata, enum setters, persistent callbacks, ownership traits, automatic conversions, and type-classification helpers.

## Important APIs and Data Structures

- `isl_class` helpers classify whether a function's first argument matches the class, whether a method is static, how to derive base/get method names, and how to name persistent callbacks.
- `generator` constructor builds the class map from exported records/functions, identifies type-based subclasses, separates constructors, enum setters, persistent callbacks, and regular methods, and extracts automatic conversions.
- Annotation helpers include `find_superclasses`, `is_subclass`, `is_overload`, `is_constructor`, `takes`, `keeps`, and `gives`.
- Type helpers classify isl object types, `isl_ctx`, `isl_bool`, `isl_stat`, `isl_size`, strings, callbacks, callback arguments, long values, and prototype argument counts.
- Naming helpers include `extract_type`, `drop_suffix`, `type_suffix`, `name_without_type_suffixes`, and `method_name`.

## Control Flow

The constructor first indexes all functions by name, adds exported records as classes, detects subclass-describing functions, and sorts them by function-name length so nested subclasses are handled predictably. It then walks exported functions, skipping subclass descriptors, maps each function to a class, and stores it as a constructor, enum setter, persistent callback setter, or regular method. Finally it records automatic conversion functions such as `isl_id_read_from_str` and `isl_val_int_from_si`.

## Dependencies

The file depends on Clang AST types and attributes, `isl_config.h`, `extract_interface.h`, standard containers/algorithms/strings, and isl annotation/naming conventions. It assumes exported isl object types are named with `isl_` prefixes and that `_copy`, `_free`, and optional `_to_str` functions exist for exported classes.

## Integration Points

All concrete generators (`plain_cpp`, `cpp_conversion`, and `python`) inherit this model. The generated language APIs are only as complete and correct as the classification performed here. `extract_interface.cc` supplies the exported declaration sets consumed by the constructor.

## Risks

The heuristic classification of enum setters and persistent callbacks can reject or misclassify APIs that violate naming/argument conventions. Missing `_copy` or `_free` functions are fatal for exported classes. Unsupported enum arguments abort generation. Clang annotation ordering differences are handled explicitly, but future AST changes can still affect superclass discovery.

## Test and Build Signals

Signals include generator construction succeeding for the full annotated API, expected class/method counts in generated outputs, fatal errors for intentionally malformed annotations, correct type-subclass `isa/as` behavior downstream, and regression coverage for overload suffix stripping, get-method naming, callback detection, and automatic conversions.
