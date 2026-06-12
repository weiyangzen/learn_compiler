# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_to_owned.rs

## Purpose
Detects unnecessary ownership conversions such as `to_owned`, `to_string`, `to_vec`, `into_owned`, `cloned`, or `copied` when borrowing would suffice.

## Important APIs/Data Structures
The entry point is `pub fn check`. Major helpers include `check_addr_of_expr`, `check_into_iter_call_arg`, `check_split_call_arg`, `check_other_call_arg`, `can_change_type`, `is_to_owned_like`, `std_map_key`, `check_if_applicable_to_argument`, and `check_borrow_predicate`.

## Control Flow
The top-level check classifies clone/copy iterator adapters versus to-owned-like calls. It then analyzes context: address-of expressions, arguments to `into_iter`, split-pattern arguments, other function/method arguments, and standard map/set borrow predicates. The deepest logic checks whether changing the expression type remains valid through parent calls, trait predicates, return types, and generic substitutions before emitting a suggestion.

## Dependencies
Uses local `implicit_clone`, `unnecessary_iter_cloned`, extensive type and trait machinery, MIR mutability, HIR parent traversal, inference obligations, source snippets, MSRV gates, and diagnostics.

## Integration Points
Emits `UNNECESSARY_TO_OWNED` and delegates cloned/copied iterator cases to `unnecessary_iter_cloned`. It is a central context-sensitive helper for many ownership-conversion method names.

## Risks
This is high-risk lint logic because removing ownership changes types, lifetimes, trait obligations, and return inference. The code contains several conservative restrictions, especially around lifetimes, generic parameters, and supported `String`/`Vec` argument rewrites.

## Test/Build Signals
Tests should cover address-of conversions, function arguments, map/set lookups, split patterns, `Cow::into_owned`, string-like `to_string`, `to_vec`, generics, lifetimes, MSRV-gated APIs, and cases requiring no lint.
