# Research: sources/rust-clippy/clippy_lints/src/ifs/ifs_same_cond.rs

## Purpose

`ifs_same_cond.rs` detects repeated conditions in consecutive if/else-if chains where later branches are unreachable or suspicious.

## Important APIs/Data Structures

The public helper is `check(cx, conds, interior_mut)`. `method_caller_is_mutable` determines whether method-call receivers may mutate or have interior mutability and therefore should not be compared with pure spanless equality.

## Control Flow

`check` groups condition expressions using `search_same` with `hash_expr`. For equality, method calls on immutable non-interior-mutable receivers use spanless equality, while other expressions use value equality to avoid side-effect false positives. Repeated groups are linted with all condition spans.

## Dependencies

Dependencies include `SpanlessEq`, `eq_expr_value`, expression hashing/search helpers, `InteriorMut`, binding initialization lookup, diagnostic item/type helpers, HIR expressions, and root syntax context.

## Integration Points

It is called by the `CopyAndPaste` pass in `ifs/mod.rs` for top-level if/else chains. The shared `InteriorMut` cache is created from lint configuration.

## Risks

The main risk is side-effect reasoning. Method calls can be pure or mutating independent of type mutability, so the file uses conservative interior-mutability and mutable-binding checks to avoid obvious false positives.

## Test/Build Signals

Tests should cover identical simple conditions, method calls on immutable receivers, mutable receivers, interior-mutable receivers, repeated function calls delegated to the sibling lint, hashes with non-equal expressions, and multi-branch groups.
