# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/params.rs

## Purpose
This file parses function, function-pointer, and closure parameter lists. It handles self parameters, parameter attributes, patterns, type ascriptions, variadics, closure shorthand, and delimiter-specific recovery.

## Important APIs and data structures
- `param_list_fn_def`, `param_list_fn_ptr`, and `param_list_closure` select a parsing flavor.
- `Flavor` distinguishes function definitions, function pointers, and closures.
- `PARAM_FIRST` combines pattern and type starters.
- Private helpers `list_`, `param`, `variadic_param`, `opt_self_param`, and `self_as_name` implement the details.

## Control flow
`list_` chooses parentheses or pipes, parses an optional self parameter for function definitions, then loops parameters with attributes and comma recovery. `param` switches by flavor: function definitions parse patterns plus required type unless variadic; function pointers parse optional named args or bare types; closures parse single patterns with optional type. `opt_self_param` recognizes value and reference self forms and consumes a following comma when needed.

## Dependencies
The module depends on attributes, patterns, types, lifetime/name helpers, and shared token sets.

## Integration points
Function item parsing uses `param_list_fn_def`; type grammar uses `param_list_fn_ptr`; closure parsing in `atom.rs` uses `param_list_closure`. Self-parameter syntax affects associated function parsing inside trait/impl item lists.

## Risks
Parameter parsing is highly context-dependent: a function pointer `ident: Type` must be distinguished from path types, closure params can omit types, and self forms have several lookahead patterns. Variadic forms interact with both fn definitions and fn pointers. Incorrect comma recovery can cascade through function bodies.

## Test/build signals
Inline tests cover normal params, empty slots, variadics, fn pointer named/unnamed args, closure params, and self params. Function, closure, and type parser fixtures are the key integration signals.
