# Research: sources/rust/compiler/rustc_target/src/callconv/sparc.rs

## Purpose
Implements 32-bit SPARC ABI classification with aggregate return indirection, aggregate argument coercion, padding, and offset tracking.

## Important APIs/Data Structures
- `classify_ret`: scalar returns extend to 32 bits; aggregate returns are indirect and advance hidden pointer offset.
- `classify_arg`: applies non-rustic indirect handling, aggregate `i32` uniform casts with optional padding, and scalar extension.
- `compute_abi_info`: initializes and advances argument offset.

## Control Flow
Return classification may add pointer-size offset for an indirect return area. Argument classification skips unsized layouts, handles layout-required indirect arguments by advancing pointer-sized offset, computes aggregate alignment clamped between i32 and i64 alignment, and sets `pad_i32` when offset alignment requires an extra slot.

## Dependencies
Uses `rustc_abi::{HasDataLayout, Size, TyAbiInterface}` and shared `ArgAbi`, `FnAbi`, `Reg`, `Uniform`.

## Integration Points
Called for `Arch::Sparc`. It shares broad offset/padding structure with MIPS32 but has its own pointer-offset handling.

## Risks
The unsized-value FIXME notes offset may not be updated. Padding depends on exact offset accounting, so hidden return pointers and indirect arguments can affect later ABI layout.

## Test/Build Signals
Tests should cover aggregate return hidden pointer offset, aggregate argument padding, scalar extension, indirect parameters, and alignment boundaries.
