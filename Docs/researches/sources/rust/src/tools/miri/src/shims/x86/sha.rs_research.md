# Research: sources/rust/src/tools/miri/src/shims/x86/sha.rs

## Purpose

This file emulates x86 SHA256 SIMD intrinsics for Miri. The SHA256 computation helpers are copied from RustCrypto's SHA256 software implementation and adapted to the lane ordering expected by x86 SIMD registers.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_sha_intrinsic` dispatches `llvm.x86.sha*` names after requiring the `sha` target feature.
- Supported operations are `256rnds2`, `256msg1`, and `256msg2`.
- Local `read` and `write` helpers convert between Miri SIMD lanes and `[u32; 4]`, reversing order because x86 is little-endian while the copied algorithm uses big-endian ordering.
- Arithmetic helpers `shr`, `shl`, `or`, `xor`, and `add` operate on `[u32; 4]`.
- SHA-specific helpers are `sha256load`, `sha256_digest_round_x2`, `sha256msg1`, and `sha256msg2`.

## Control flow

The dispatcher strips the `llvm.x86.sha` prefix, validates C ABI-compatible signatures, projects operands and destination to four-lane SIMD vectors, asserts all lane counts are four, reads registers into `[u32; 4]`, computes the selected SHA operation, and writes the result back in reversed lane order.

`sha256_digest_round_x2` performs two SHA256 compression rounds using rotate, choose, and majority formulas. `sha256msg1` computes part of the message schedule with sigma0 over a loaded vector. `sha256msg2` computes later schedule words using sigma1 and wrapping additions.

## Dependencies

The file depends on `rustc_abi::CanonAbi`, Miri SIMD projection and scalar conversion helpers, and target-feature validation. The SHA arithmetic is local and uses wrapping `u32` operations.

## Integration points

`x86/mod.rs` delegates intrinsic names beginning with `sha` to this file. The handled operations correspond to Rust `core::arch` SHA intrinsics lowered to LLVM x86 SHA names.

## Risks

Correctness is sensitive to lane ordering. The explicit reverse in `read` and `write` is central; changing vector layout assumptions would break results. The file only implements SHA256-related instructions, not SHA1 or broader crypto intrinsics.

The copied software logic must remain semantically aligned with the Intel intrinsic definitions. Since the implementation uses wrapping arithmetic and bit rotations, small formula errors can silently produce wrong digests.

## Test/build signals

There are no local tests. Guardrails are the `sha` target-feature check, signature validation, four-lane assertions, and scalar conversion checks. The module-level comments cite RustCrypto as the source for the software SHA256 routines.
