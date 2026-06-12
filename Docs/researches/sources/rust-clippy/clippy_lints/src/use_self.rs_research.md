# Research: sources/rust-clippy/clippy_lints/src/use_self.rs

## Purpose
Implements `USE_SELF`, suggesting `Self` instead of repeating the enclosing type name in impls and optionally recursive type definitions.

## Important APIs/Data Structures
`UseSelf` stores MSRV, a `StackItem` stack, and recursive-type-definition configuration. Helpers include `SkipTyCollector`, `check_path`, `lint_path_to_variant`, `ty_is_in_generic_args`, `ty_contains_ty`, and `same_lifetimes`.

## Control Flow
On item entry, the pass pushes a check context for eligible impls or configured struct/enum definitions. Trait impl methods collect HIR type nodes that must be skipped when the trait declaration used the concrete type. Type, expression, and pattern hooks compare encountered paths/types with the impl self type, then suggest `Self` where MSRV and lifetime checks allow.

## Dependencies
Depends on `clippy_config`, `clippy_utils` MSRV/type/proc-macro helpers, rustc HIR generics, paths, patterns, typeck, trait signatures, and middle-type lifetime information.

## Integration Points
State is scoped by HIR item traversal and participates in type, expr, and pattern hooks. It integrates with MSRV feature gates for enum variant aliases and with configuration for recursive self in type definitions.

## Risks
This lint is sensitive to trait impl semantics, const generic positions, elided lifetimes, macro expansions, and type aliases. Incorrect skip collection could suggest invalid `Self` in trait-required concrete types.

## Test/Build Signals
Tests should cover inherent impls, trait impls, constructors, enum variants, patterns, return types, const generics, lifetimes, recursive type definitions, MSRV gates, and proc macros. Build signals include rustc HIR/type API drift.
