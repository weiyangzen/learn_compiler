# Research: sources/rust/compiler/rustc_codegen_cranelift/src/pointer.rs

## Purpose
This file defines a pointer abstraction that preserves stack-slot and immediate-offset information to improve generated Cranelift IR quality.

## Important APIs/Data Structures
`Pointer` stores a `PointerBase` plus an `Offset32`. `PointerBase` can be `Addr(Value)`, `Stack(StackSlot)`, or `Dangling(Align)`. Methods include constructors, `get_addr`, constant and dynamic offsetting, `load`, and `store`.

## Control Flow
Offset methods try to keep offsets in Cranelift's immediate offset form. If an offset cannot fit, they materialize an address value and reset the offset. Loads and stores select `load/store` for address bases and `stack_load/stack_store` for stack slots.

## Dependencies
It depends on Cranelift `Value`, `StackSlot`, `MemFlags`, `Offset32`, rustc `Align`, and `FunctionCx` from the local prelude.

## Integration Points
`CValue`, `CPlace`, vtable access, unsizing, and many lowering paths use `Pointer` for memory locations. It is also used to represent ZST dangling addresses with alignment-preserving values.

## Risks
Dangling pointers must never be loaded or stored; those paths are unreachable. Offset overflow handling panics if the combined offset is not representable in `i64`. The dangling address is the alignment value, so code must not treat it as dereferenceable memory.

## Test/Build Signals
Stack allocation, field projection, array indexing, ZST handling, and large-offset tests exercise this abstraction. CLIF output should show stack-slot operations where possible instead of unnecessary address materialization.
