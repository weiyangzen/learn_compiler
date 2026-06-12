# Research: sources/rust/tests/ui/delegation/generics/free-fn-to-trait-method.rs

## Purpose
This negative and positive mixed test validates delegated free functions for trait methods involving defaults, lifetimes, and bounds.

## Important APIs/Data Structures
`default_param::Trait<T = u32>` defines `foo`; `types_and_lifetimes::Trait<'a, T>` defines lifetime-generic `foo`; `bounds::Trait<T>` defines `foo<U: Clone>` with `T: Copy`.

## Control Flow
`main()` calls the first two delegated functions successfully, then calls `bounds(&0u8, S, U)` with types that violate `Copy` and `Clone`.

## Dependencies
It uses `fn_delegation`, default trait parameters, early lifetimes, method generic bounds, and where clauses.

## Integration Points
The file validates default parameter non-substitution, lifetime argument ordering, and bound propagation in delegated functions.

## Risks
The first call intentionally relies on default trait parameters not being substituted; compiler behavior changes there would affect the positive part.

## Test/Build Signals
Expected signal is compile failure only at the final `bounds` call for missing `Copy` on `S` and `Clone` on `U`.
