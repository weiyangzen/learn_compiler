# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/merge_match_arms.rs

## Purpose
This handler implements `merge_match_arms`, combining consecutive match arms with identical bodies into one arm whose patterns are joined by `|`. It includes type checks for bindings so merged arms do not combine same-named bindings with incompatible types.

## Important APIs/Data Structures
- `merge_match_arms(acc, ctx)` is the assist entry point.
- `get_arm_types` recursively extracts named binding types from a match arm pattern.
- `are_same_types` compares binding-name/type mappings between candidate arms.
- `contains_placeholder` detects wildcard patterns; any wildcard in merged arms collapses the merged pattern to `_`.
- `successors` and `neighbor(..., Direction::Next)` iterate the current and following arms.

## Control Flow
The assist finds the match arm at the trimmed cursor offset and rejects arms with guards. It records the current arm expression text, binding type map, and whether the user selected a multi-arm range. It then walks consecutive arms starting at the current one while each candidate has no guard, has the same expression text, remains inside the selection if a multi-arm selection is active, and has compatible binding types.

If at least two arms qualify, the edit constructs the merged pattern text. Wildcards take precedence and produce `_`; otherwise patterns are joined with ` | `. It replaces the full text range from the first merged arm through the last merged arm with a single `pattern => expr,` arm.

## Dependencies
The implementation depends on HIR type information for pattern bindings, `FxHashMap`, syntax neighbor traversal, AST match arm/pattern APIs, and assist text-range editing.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("merge_match_arms")`. It integrates semantic binding type lookup through `ctx.sema.type_of_binding_in_pat`, which makes it more conservative than a purely textual merge.

## Risks
Body comparison is exact syntax text equality, so semantically equivalent but differently formatted bodies are not merged. Guards are unsupported. The replacement string is manually formatted and may not preserve comments between arms. Binding type comparison only checks bindings discovered by recursive pattern traversal and requires matching names and concrete type equality.

## Test/Build Signals
Tests cover simple merges, multi-arm selections, wildcard handling, guarded-arm rejection, non-identical body rejection, binding type compatibility, nested patterns, and avoiding unsafe merges for same binding names with different types.
