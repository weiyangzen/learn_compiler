# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anonymous-template-types.rs

## Purpose
This snapshot verifies generation of template types with anonymous or placeholder template parameters and aliases.

## Important APIs/data structures
`Foo<T>` and `Quux<V>` are generic `#[repr(C)]` structs using `PhantomData<UnsafeCell<_>>` plus address bytes. `Bar` and `Lobo` are concrete one-byte addressable structs. `AliasWithAnonType` aliases `c_char`.

## Control flow
Generated generic `Default` implementations zero-initialize where needed. There is no algorithmic control flow.

## Dependencies
The file uses `PhantomData`, `UnsafeCell`, `MaybeUninit`, raw C character types, and standard derives.

## Integration points
This is a golden output for C++ template lowering, anonymous template argument naming, and aliases involving anonymous types.

## Risks
Generic zero-initialization is potentially unsound for arbitrary template parameters if used semantically. Alias simplification must not erase ABI-relevant type information.

## Test/build signals
Compilation validates generic type definitions, derive bounds, and the alias. Snapshot comparison catches generated name and trait-surface drift.
