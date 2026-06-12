# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-674-2.rs

## Purpose
validates JS namespace template aliases and root-level structs.

## Important APIs/Data Structures
`root::JS::Rooted`, alias `Rooted_ElementType<T>`, structs `c`, `B`, and `StaticRefPtr`.

## Control Flow
no runtime flow beyond compile-time layout constants.

## Dependencies
depends on nested modules and primitive field layout.

## Integration Points
integrates template specialization layout checks with namespaced aliases.

## Risks
risk is namespace path confusion or incorrect specialization size checks.

## Test/Build Signals
layout assertions for `c`, `B`, and `StaticRefPtr<B>` provide signals.
