# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/generic_args.rs

## Purpose
This file parses generic argument lists and individual generic arguments in expression/type paths. It handles lifetimes, types, associated type bindings/bounds, const arguments, and turbofish-style expression generic arguments.

## Important APIs and data structures
- `opt_generic_arg_list_expr` parses expression-position `::<...>` argument lists.
- `GENERIC_ARG_FIRST` identifies possible generic argument starts.
- `generic_arg` parses one argument and returns whether it consumed a valid argument.
- `const_arg_expr` and `const_arg` parse const generic arguments.
- `type_arg` wraps a parsed type in a `TYPE_ARG` node.

## Control flow
Expression-position parsing requires `::` with `<` two tokens ahead, then uses shared `delimited`. `generic_arg` dispatches lifetimes, consts, paths, associated item bindings (`=`), associated type bounds (`:`), macro type arguments, or normal type arguments. Const arguments accept blocks, literals, booleans, negative literals, and path expressions, otherwise recover to comma/greater-than.

## Dependencies
The module depends on `types`, `paths`, `generic_params::bounds`, `items::macro_call_after_excl`, expression literal/block parsing, and shared grammar helpers.

## Integration points
Path parsing calls `generic_args` from expression and type path argument handling. Generic parameter defaults also reuse const-argument parsing. Associated type/const bindings integrate with trait bounds and type parsing.

## Risks
Distinguishing type paths, associated type bindings, associated const bindings, and const args is ambiguous. Edition-2015 `dyn` handling is special-cased. Recovery for missing associated bindings emits targeted diagnostics and must not consume delimiters incorrectly. Macro type arguments require careful `!` handling.

## Test/build signals
Inline tests cover generic arg recovery, associated type equality/bounds, const args, macro inside generic args, and edition behavior. Type/path parser fixtures are the strongest integration signal.
