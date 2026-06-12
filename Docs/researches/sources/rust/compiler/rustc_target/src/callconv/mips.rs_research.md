# Research: sources/rust/compiler/rustc_target/src/callconv/mips.rs

## Purpose
Implements 32-bit MIPS ABI classification, including aggregate return indirection and argument offset tracking for aggregate coercion and padding.

## Important APIs/Data Structures
- `classify_ret`: scalars extend to 32 bits; aggregate returns become indirect and advance argument offset by pointer size.
- `classify_arg`: tracks current argument offset, aggregate alignment, optional `pad_i32`, and integer chunk casts.
- `compute_abi_info`: initializes offset and classifies return then arguments.

## Control Flow
The return may consume hidden pointer space when indirect. For arguments, unsized values are skipped with a FIXME about offset updates. Layout-required indirect arguments consume pointer-sized offset. Aggregate arguments are cast to uniform `i32` chunks and may request `pad_i32` if the current offset is not aligned. Scalars extend to 32 bits. Offset is aligned and advanced after each sized argument.

## Dependencies
Uses `rustc_abi::{HasDataLayout, Size, TyAbiInterface}` and shared `ArgAbi`, `FnAbi`, `Reg`, and `Uniform`.

## Integration Points
Called for `Arch::Mips` and `Mips32r6`. `mips64.rs` references this file's offset strategy in comments.

## Risks
Offset accounting directly affects padding and register placement; the unsized FIXME is a known gap. Aggregate casts rely on backend interpretation of `pad_i32`.

## Test/Build Signals
Tests should cover aggregate return hidden pointer offset, aggregate argument padding, alignment edge cases, indirect parameters, and scalar integer extension.
