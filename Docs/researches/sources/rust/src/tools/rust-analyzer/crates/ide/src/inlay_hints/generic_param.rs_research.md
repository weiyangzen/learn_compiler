# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/generic_param.rs

## Purpose

This file implements inlay hints for explicit generic arguments, labeling each type, lifetime, or const argument with the corresponding generic parameter name.

## Important APIs/Data Structures

- `hints` is the entry point for `AnyHasGenericArgs`.
- `GenericParameterHints` carries the independent type, lifetime, and const toggles.
- `generic_def_for_node` maps a generic argument list back to the semantic generic definition.
- `hir::GenericParam` variants provide parameter names and source locations.
- `get_segment_representation` normalizes generic argument syntax for name-similarity suppression.

## Control Flow

The function exits if all generic parameter hint categories are disabled or the node has no generic arguments. It resolves the generic definition for the argument list, filters out implicit type parameters, and skips leading lifetime parameters when the argument list does not start with a lifetime.

Each parameter is zipped with one argument. Associated type arguments are ignored. The function checks that the argument kind matches an enabled parameter kind, obtains the parameter name, and suppresses hints when the argument text already resembles the parameter name. It then maps the argument range back to the original file and emits a before-position hint with an optional linked location to the parameter definition.

## Dependencies

The implementation uses `either::Either`, `ide_db::active_parameter::generic_def_for_node`, `FamousDefs`, syntax generic argument traits, `param_name::is_argument_similar_to_param_name`, and crate-local inlay hint types.

## Integration Points

This module is called for syntax nodes that have generic arguments. It reuses parameter-name heuristics so generic labels avoid the same obvious duplication as function parameter hints. Linked locations integrate with the global lazy location mechanism.

## Risks

The function pairs semantic params and syntax args with `zip`, so mismatched or incomplete generic argument lists must safely produce no hint rather than panic. Lifetime elision rules are approximated by checking whether the argument list starts with a lifetime. Name-similarity suppression can hide labels users might still want.

## Test/Build Signals

Tests cover type-only, lifetime-and-type, omitted lifetime, const-only, mixed lifetime/type/const arguments, associated type arguments, similar-name suppression, const-only config, and mismatching arguments.
