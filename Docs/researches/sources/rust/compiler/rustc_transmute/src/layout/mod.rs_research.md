# Research: sources/rust/compiler/rustc_transmute/src/layout/mod.rs

## Purpose
This module defines shared layout vocabulary for transmutability: bytes, references, definition markers, regions, and types. It also exposes tree and DFA layout representations.

## Important APIs/Data Structures
`Byte` represents inclusive-exclusive byte ranges plus a synthetic uninitialized byte value at 256. `Reference<R, T>` captures region, mutability, referent type, size, and alignment. Traits `Def`, `Region`, and `Type` abstract over test and rustc contexts.

## Control Flow
The module provides constructors and conversions for byte values/ranges, debug formatting for uninit-aware ranges, display for references, and trait impls for never-type test placeholders. Under the `rustc` feature it defines layout `Def` nodes and `layout_of`.

## Dependencies
It depends on `std::fmt`, `Hash`, ranges, and conditionally on `rustc_abi` and `rustc_middle` layout APIs.

## Integration Points
`layout::tree` and `layout::dfa` use these core abstractions. `maybe_transmutable` depends on `Def::has_safety_invariants` and reference metadata to compute safety, alignment, lifetime, and mutability conditions.

## Risks
`Byte::uninit` is represented as the full range including ordinary bytes and synthetic uninit, so checks must interpret it carefully. The rustc `Def::has_safety_invariants` implementation conservatively treats non-primitives as carrying safety invariants, which can reject transmutations unless safety is assumed.

## Test/Build Signals
Signals include unit tests for pruning safety definitions, uninit transmutability, and reference transmutability. Feature-enabled builds validate that rustc layout erasure compiles.
