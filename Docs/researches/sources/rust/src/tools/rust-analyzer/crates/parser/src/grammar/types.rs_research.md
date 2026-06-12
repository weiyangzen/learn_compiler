# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/types.rs

## Purpose
Implements Rust type grammar for path, tuple, array, slice, pointer, reference, function pointer, `for`, `impl Trait`, `dyn Trait`, never, inferred, macro, and bounded trait-object-like types.

## Important APIs/Data Structures
`type_`, `type_no_bounds`, `ascription`, `for_type`, `path_type_bounds`, `opt_type_bounds_as_dyn_trait_type`, and `is_dyn_weak` are the main callable pieces. Key sets are `TYPE_FIRST` and `TYPE_RECOVERY_SET`.

## Control Flow
`type_with_bounds_cond` performs token dispatch and routes to specialized parsers. Several branches parse a base type and then optionally wrap it into `DYN_TRAIT_TYPE` with `TYPE_BOUND_LIST` when `+` bounds follow. Array/slice and tuple/paren classification is decided after inner content and separators are seen.

## Dependencies
Depends on path, generic parameter/bound, expression, params, and item/ABI helpers. It uses `Parser` marker operations heavily for retroactive wrapping of path and macro types into bound lists.

## Integration Points
Used by item declarations, parameter lists, return types, generics, casts/ascriptions, and macro fragment entry points. Its syntax kinds feed downstream AST consumers in rust-analyzer's syntax layer.

## Risks
Edition-sensitive weak `dyn`, optional bounds, ambiguous `<...>` starts, array const-arg recovery, and raw pointer mutability diagnostics are high-risk because small token-set changes can alter wide parse surfaces.

## Test/Build Signals
Covered by fixtures such as `array_type`, `pointer_type_mut`, `pointer_type_no_mutability`, `fn_pointer_type`, `for_type`, `impl_trait_type`, `dyn_trait_type`, `macro_call_type`, `path_type_with_bounds`, and `bare_dyn_types_with_leading_lifetime`.
