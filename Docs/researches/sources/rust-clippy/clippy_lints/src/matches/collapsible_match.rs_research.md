# Research: sources/rust-clippy/clippy_lints/src/matches/collapsible_match.rs

## Purpose
Provides helper logic for the matches module's `COLLAPSIBLE_MATCH` lint, detecting nested `match`/`if let`/`if` constructs that can be merged into an outer pattern or guard.

## Important APIs/Data Structures
Key functions are `check_match`, `check_if_let`, `check_arm`, `arm_is_wild_like`, `find_pat_binding_and_is_innermost_parent_pat_struct`, `build_ref_method_chain`, and `pat_bindings_moved_or_mutated`. `MovedVarDelegate` implements `ExprUseVisitor` delegation to detect moved bindings.

## Control Flow
`check_match` identifies a wild-like fallback arm and checks each arm. `check_if_let` forwards a single outer if-let to `check_arm`. `check_arm` first tries to collapse an inner if-let/match into an outer pattern: it verifies the inner scrutinee is a binding from the outer pattern, else branches are compatible, the binding is unused in guards/body, OR-pattern restrictions pass, and reference operators can be represented by method chains. If that fails for outer matches, it can collapse an inner `if` into a match guard when only wildcard arms follow and pattern bindings are not moved or mutated.

## Dependencies
Uses `IfLetOrMatch`, `If`, `SpanlessEq`, local usage and mutation analysis, expression use visitor, pattern utilities from the parent matches module, and collapsible-if helpers for parentheses.

## Integration Points
Not a standalone lint pass; called from the matches lint module. It emits `COLLAPSIBLE_MATCH` diagnostics with help or multipart suggestions.

## Risks
Pattern merging is semantically sensitive around guards, reference operators, moves, mutations, and fall-through arms. Many checks are conservative to avoid changing match behavior.

## Test/Build Signals
Tests should cover nested if-let/match, wild-like arms, `None` fallbacks, reference/deref chains, struct-field patterns, guard merging, moved/mutated bindings, OR-pattern MSRV restrictions, and else-body equivalence.
