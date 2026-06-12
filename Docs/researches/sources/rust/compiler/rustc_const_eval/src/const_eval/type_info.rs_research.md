# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/type_info.rs

## Purpose
This file writes `core::mem::type_info::TypeInfo` values during CTFE. It maps rustc type kinds into the runtime type-info ADTs used by reflection-style const intrinsics.

## Important APIs/Data Structures
- `allocate_fill_and_write_slice_ptr` allocates an array, fills elements through a callback, and writes an immutable slice pointer.
- `write_type_info` is the main dispatcher for `TyKind`.
- Field writers cover tuple fields, arrays, slices, integers, floats, references, raw pointers, and function pointers.
- `write_field` writes field metadata: name, type id, and byte offset.

## Control Flow
`write_type_info` asserts the destination has the `Type` lang item type, iterates its fields, and fills the `kind` enum by downcasting to variants named for Rust type categories. For compound kinds it delegates to specific writers; unsupported or not-yet-modeled type kinds become `Other`. Writers generally iterate the destination ADT fields by symbol name, project each field, and write scalars, `TypeId`s, strings, slice pointers, or discriminants.

## Dependencies
The file depends on `CompileTimeMachine`, interpreter allocation/projection/write APIs, `LangItem::Type`, `TyKind`, layout computation, `ScalarInt`, ABI names, symbol names in the type-info ADTs, and the sibling `adt` module for structs/unions/enums.

## Integration Points
`machine.rs` calls `write_type_info` for the `type_of` intrinsic. `dyn_trait.rs` supplies the dynamic-trait branch, and `type_info/adt.rs` supplies ADT-specific serialization. `write_type_id` and string allocation helpers come from the interpreter/type-id infrastructure.

## Risks
The implementation is tightly coupled to the exact field and variant names of `core::mem::type_info`. Unsupported type kinds are collapsed to `Other`, which may be intentional but loses detail. `FnPtr` currently skips lifetime-bound handling. Offsets depend on computed layout and generic substitution; layout errors propagate as interpreter errors.

## Test/Build Signals
Signals include CTFE tests for `type_of` across primitive, tuple, array, slice, reference, pointer, dyn trait, fn pointer, and unsupported types. Build failures would follow from changed lang item type definitions or renamed `sym::*` fields/variants.
