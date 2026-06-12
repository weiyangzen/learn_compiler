# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/metadata/type_map.rs

## Purpose

This file implements the debuginfo type cache and recursive type construction mechanism. It ensures LLVM DI type nodes are reused by stable unique IDs and lets aggregate types refer to themselves or mutually recursive children without infinite expansion.

## Important APIs/Data Structures

`UniqueTypeId` identifies normal Rust types, enum variant parts, variant struct types, cpp-like variant wrapper types, and vtable types. Its constructors assert that input types and trait refs are fully normalized, and it can generate a stable hash string for LLVM's unique ID field.

`TypeMap` maps `UniqueTypeId` to `DIType`. `DINodeCreationResult` records whether the node was already inserted. `Stub` selects struct, union, or vtable-holder struct creation. `StubInfo` ties a provisional DI node to its unique ID.

`build_type_with_children` is the central helper for aggregate type construction.

## Control Flow

Aggregate builders first create a stub DI node with `stub`, then call `build_type_with_children`. That function verifies no previous mapping exists, optionally tracks ADT construction on `adt_stack`, inserts the stub into the `TypeMap`, builds member and generic child arrays, and replaces the composite type arrays through LLVM.

The early TypeMap insertion breaks ordinary recursion: if a field asks for the same type while children are being built, it finds the stub. The ADT stack additionally detects expanding recursive generics such as `Recursive<Wrap<T>>` and returns the stub without walking indefinitely.

## Dependencies

The file depends on stable hashing, `TyCtxt` normalization assertions, ABI size/alignment values, LLVM DIBuilder composite-type APIs, debug context utilities, and the metadata module's file-location helpers.

## Integration Points

All aggregate builders in `metadata.rs` and `metadata/enums/*` use these helpers. `CodegenUnitDebugContext` owns the `TypeMap` and ADT stack used here.

## Risks

Unique IDs must distinguish every synthetic debuginfo type that LLVM needs to keep separate. Missing normalization can cause duplicate or unstable metadata. Recursive generic detection is conservative and must avoid both infinite expansion and over-collapsing useful type detail.

## Test/Build Signals

Signals include successful debuginfo emission for recursive structs/enums, generic recursive types, vtables, and enum variants. LLVM IR should contain stable unique IDs and avoid duplicate-type insertion ICEs.
