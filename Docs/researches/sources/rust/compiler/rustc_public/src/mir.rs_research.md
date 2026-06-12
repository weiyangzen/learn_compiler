# Research: sources/rust/compiler/rustc_public/src/mir.rs

## Purpose
This module is the public module hub for `rustc_public` MIR representation and utilities.

## Important APIs/data structures
It declares submodules `alloc`, `body`, `mono`, `pretty`, and `visit`. It reexports all items from `body` and the `MirVisitor` and `MutMirVisitor` traits from `visit`.

## Control flow
There is no runtime control flow. The file controls module visibility and reexport shape for MIR consumers.

## Dependencies
The module depends on the sibling MIR files listed above.

## Integration points
Users importing `rustc_public::mir::*` receive the core MIR body types and visitor traits from this module. Other crate modules refer to `crate::mir` as the namespace for MIR bodies, allocations, monomorphized items, pretty printing, and visitors.

## Risks
Changing visibility or reexports here is a public API change. Keeping `body` private while reexporting its contents means path stability depends on these reexports.

## Test/build signals
Builds catch missing submodules and broken reexports. API tests should verify expected items are available through `rustc_public::mir`.
