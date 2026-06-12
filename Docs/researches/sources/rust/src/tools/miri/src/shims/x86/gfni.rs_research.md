# Research: sources/rust/src/tools/miri/src/shims/x86/gfni.rs

## Purpose

This file emulates selected GFNI x86 intrinsics for Miri. It implements affine byte transforms, inverse affine byte transforms, and GF(2^8) byte multiplication for 128-, 256-, and 512-bit vector widths.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_gfni_intrinsic` dispatches GFNI instruction names that live under the broader `llvm.x86.` namespace rather than a dedicated `gfni` namespace.
- `affine_transform` implements `vgf2p8affineqb.*` and `vgf2p8affineinvqb.*`.
- `TABLE` is a compile-time 256-entry inverse lookup table used for inverse affine transforms.
- `gf2p8_mul` is a const finite-field multiplication helper using reduction polynomial `0x11b`.

## Control flow

The dispatcher strips the `llvm.x86.` prefix, requires the `gfni` target feature, and then requires `avx` for `.256` forms or `avx512f` for `.512` forms. It matches affine, inverse affine, and multiply operations.

Affine transforms project operands as SIMD vectors, read the immediate byte, and process lanes in groups of eight. Each group of eight bytes from `right` forms an 8x8 bit matrix. Each byte from `left` is optionally replaced by its inverse-table value, multiplied by the bit matrix through parity computations, XORed with `imm8`, and written to the destination.

GF multiplication projects the operands lane-wise and writes `gf2p8_mul(left, right)` for each byte lane. The multiplication helper performs polynomial multiplication followed by reduction with `x^8 + x^4 + x^3 + x + 1`.

## Dependencies

The file depends on `rustc_abi::CanonAbi`, compiler type and symbol APIs, Miri SIMD projection helpers, and target-feature validation. The math itself is implemented locally with integer operations and a static table.

## Integration points

`x86/mod.rs` identifies GFNI by instruction-name prefixes (`vgf2p8affine` and `vgf2p8mulb`) and delegates to this file. The file returns `NeedsReturn` for handled operations and `NotSupported` otherwise.

## Risks

Affine transform correctness depends on lane grouping in chunks of eight and matrix bit ordering. The inverse table is generated at compile time using `gf2p8_mul`; any bug in the const multiply routine affects both inverse-table generation and multiplication.

Feature gating combines GFNI with width-specific AVX/AVX512 requirements. Missing a width suffix case would lead to unsupported results for valid intrinsics.

## Test/build signals

There are no local tests. Runtime checks include feature validation, signature validation, SIMD length assertions, and per-lane scalar conversions. The static `TABLE` is compile-time evaluated, so build success also validates const evaluation of the field arithmetic.
