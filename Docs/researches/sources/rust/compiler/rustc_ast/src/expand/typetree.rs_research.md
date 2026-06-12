# Research: sources/rust/compiler/rustc_ast/src/expand/typetree.rs

## Purpose

`expand/typetree.rs` defines Rust AST-side wrappers for Enzyme type trees, which describe memory layout and element kinds for autodiff lowering.

## Important APIs and Data Structures

- `Kind` classifies memory fragments as `Anything`, `Integer`, `Pointer`, `Half`, `Float`, `Double`, `F128`, or `Unknown`.
- `TypeTree(Vec<Type>)` stores a list of offset-specific type descriptions.
- `TypeTree::new`, `all_ints`, and `int(size)` construct empty and integer-filled trees.
- `FncTree` stores argument type trees and a return type tree.
- `Type` records `offset`, `size`, `kind`, and child `TypeTree`.
- `Type::add_offset` shifts a type's offset, with `-1` treated as an everywhere marker that becomes the added offset.
- `Display for Type` delegates to debug formatting.

## Control Flow

The constructors allocate simple vectors of `Type` entries. `int(size)` emits one byte-sized integer entry per byte offset. `add_offset` adjusts one `Type`, preserving size, kind, and child tree. No semantic analysis happens in this file.

## Dependencies

The module uses standard formatting traits and derives encode/decode/stable hash traits through `crate::expand`.

## Integration Points

Autodiff attribute handling and Enzyme lowering use these structures to pass rustc-derived memory shape information into backend logic. `FncTree` is the function-level aggregate for argument and return type descriptions.

## Risks

The module-level comments explicitly warn that the TypeTree model mirrors Enzyme limitations and may be inaccurate in places. MIR representations can differ from source-level Rust types, so frontend-generated type trees may misdescribe some layouts. The `-1` everywhere convention is backend-specific and easy to mishandle when shifting offsets.

## Test and Build Signals

Build-time encode/decode/stable-hash derives verify basic structural compatibility. Meaningful validation requires autodiff/Enzyme tests that compare generated type trees against expected backend behavior, especially for arrays, pointers, floats, and aggregate layouts.
