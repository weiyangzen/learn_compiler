# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/introduce_named_lifetime.rs

## Purpose
This handler implements `introduce_named_lifetime`, replacing an anonymous lifetime `'_` with a generated named lifetime and adding that lifetime to the surrounding function or impl generic parameter list. For functions, it can also add the same lifetime to an elided input reference when there is an unambiguous source.

## Important APIs/Data Structures
- `introduce_named_lifetime(acc, ctx)` is the assist entry point.
- `generate_unique_lifetime_param_name` picks the first unused lifetime from `'a` through `'z`.
- `generate_fn_def_assist` handles anonymous lifetimes inside functions.
- `generate_impl_def_assist` handles anonymous lifetimes inside impl headers.
- `NeedsLifetime` represents either a `self` reference parameter or a regular reference type needing an inserted lifetime.
- `insert_new_generic_param_list_fn`, `insert_new_generic_param_list_imp`, and `insert_lifetime_param` edit generic parameter lists.

## Control Flow
The assist requires the cursor to be on an `ast::Lifetime` whose text is exactly `'_`. It finds the nearest containing function first, otherwise a containing impl. In function context, it selects a fresh lifetime name, finds either an elided `&self` lifetime or exactly one regular parameter reference without a lifetime, and refuses the assist if multiple unnamed parameter references make the source lifetime ambiguous.

The edit adds the new lifetime to an existing generic parameter list or creates one after the function name or `impl` keyword. It replaces the selected `'_` lifetime with the new name. In function context, when an input reference was identified, it inserts the same lifetime after the ampersand with a following space.

## Dependencies
The handler depends on AST lifetime, function, impl, parameter, and reference type nodes; syntax editing positions; `FxHashSet` for used lifetime collection; and assist registration. It uses syntax token ranges rather than HIR type inference.

## Integration Points
The assist uses `AssistId::refactor("introduce_named_lifetime")` and writes a single current-file edit. It cooperates with rust-analyzer generic-list editing conventions but implements the insertion locally.

## Risks
The comments note unresolved cases: choosing among multiple anonymous lifetimes and supporting return-position lifetime introduction like `fn fun(f: &Foo) -> &$0Foo`. The name generator can only choose single-letter lifetimes through `'z`; if all are used, the assist is unavailable. Ambiguous function parameters are rejected conservatively.

## Test/Build Signals
Tests cover impl and function contexts, existing and missing generic parameter lists, `self` reference insertion, single elided parameter references, ambiguity rejection, lifetime name collision avoidance, and unsupported cursor positions.
