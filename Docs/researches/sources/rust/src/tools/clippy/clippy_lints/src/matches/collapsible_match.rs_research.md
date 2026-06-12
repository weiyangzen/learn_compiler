# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/collapsible_match.rs

## Purpose
Finds nested `match` or `if let` constructs that can be collapsed into an outer pattern, and match arms whose inner `if` can become a guard.

## Important APIs/Data Structures
The module provides `check_match` and `check_if_let` for the parent `matches` lint pass. Core helpers include `check_arm`, `arm_is_wild_like`, `find_pat_binding_and_is_innermost_parent_pat_struct`, `build_ref_method_chain`, and `pat_bindings_moved_or_mutated`. `MovedVarDelegate` tracks moved locals via `ExprUseVisitor`.

## Control Flow
For an outer match, `check_match` finds a wild-like else arm and checks each arm. For if-let, `check_if_let` delegates directly. `check_arm` parses the outer body for an inner `if let` or two-arm match, proves the inner scrutinee is a binding from the outer pattern, ensures else branches are equivalent, and confirms that binding is not used where collapsing would change behavior. It then emits help showing how to combine patterns. A second path collapses an inner `if` into a match guard when no later non-wild arms can be affected.

## Dependencies
Uses `IfLetOrMatch`, `If`, mutation analysis, local-use analysis, `SpanlessEq`, reference operator helpers, pattern utilities, expression-use visitor, and the parent lint `COLLAPSIBLE_MATCH`.

## Integration Points
This is a submodule called by the broader `matches` lint driver. It respects MSRV constraints for disallowed OR patterns and shares guard-suggestion helpers from `collapsible_if`.

## Risks
Collapsing patterns can alter move/borrow behavior or arm reachability, so the module uses many conservative checks. Some diagnostics are help-only rather than automatic suggestions.

## Test/Build Signals
Tests should cover nested match/if-let, wildcard and `None` else arms, guards, binding use in bodies and guards, reference method-chain labels, struct-field pattern labels, moved/mutated bindings, and arms after a candidate.
