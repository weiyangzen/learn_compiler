# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/inline_type_alias.rs

## Purpose
This file implements type alias inlining assists. `inline_type_alias` replaces a single alias use with its concrete type, while `inline_type_alias_uses` replaces all found uses of a selected alias and deletes the alias definition. The implementation handles lifetime, type, and const generic substitution, including omitted defaults where possible.

## Important APIs/Data Structures
- `inline_type_alias_uses(acc, ctx)` performs all-usages inlining for an alias definition.
- `inline_type_alias(acc, ctx)` performs single-use inlining for a path type, including `Self` type in impl contexts.
- `Replacement` represents either generic substitution maps or a plain concrete type replacement.
- `LifetimeMap` maps alias lifetime parameters to provided lifetimes or wildcard lifetimes.
- `ConstAndTypeMap` maps alias const/type parameters to provided args or default values.
- `ConstOrTypeGeneric` abstracts over const/type params and args.
- `create_replacement` edits a cloned concrete type syntax tree to apply substitutions and remove wildcard lifetimes.
- `get_type_alias` resolves a path type back to its AST type alias definition to preserve generic parameter order.

## Control Flow
All-usages inlining starts at a type alias name, resolves the HIR alias, collects usage references, and registers an assist only if at least one usage exists. During editing, it parses each file with usages, splits references into path types and use trees, removes simple use imports, replaces each path type with the substituted concrete type, and deletes the alias definition either in the usage pass for the definition file or in a final current-file edit.

Single-use inlining finds a path type. If the path is `Self`, it resolves `SelfType` to the surrounding impl self type and performs a plain replacement. Otherwise it resolves the alias definition, builds a `Replacement` based on alias and instance generics, then replaces the selected path type with the substituted concrete type.

Generic substitution first builds lifetime and const/type maps. Missing lifetimes default to `'_`; omitted const/type generics use defaults when present and otherwise reject the assist. `create_replacement` traverses the concrete type syntax, replaces lifetime and name references, removes wildcard lifetime args and associated commas/whitespace, drops empty generic arg lists, and applies replacements/deletions through `SyntaxEditor`.

## Dependencies
The file depends on HIR path resolution and source lookup, usage search, import cleanup, `split_refs_and_uses` from `inline_call`, syntax factory/editor APIs, `FxHashMap`, and `itertools` helpers.

## Integration Points
The assists use `AssistId::refactor_inline` IDs. `inline_type_alias_uses` is cross-file and uses builder file edit routing. Import cleanup mirrors function all-callers inlining behavior for references that are only imports. The single-use assist also integrates with impl `Self` replacement.

## Risks
Comments identify future work: expression uses like `A::new()` are unsupported, and unused alias removal for partial cases is limited. Generic compatibility is not fully validated; the code maps arguments by position and may substitute type args and const args according to alias parameter order. Lifetime omission/removal logic is syntax-sensitive, especially comma handling and empty angle-bracket removal. All-usages inlining deletes the alias even though some path-type replacements may be skipped if substitution fails.

## Test/Build Signals
The embedded tests cover plain aliases, all-uses inlining, generic defaults, lifetimes, const generics, wildcard lifetime elision, too many or missing generics, `Self` inlining, import cleanup, and negative expression/unsupported scenarios.
