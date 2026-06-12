# Research: sources/rust/src/tools/miri/src/shims/x86/aesni.rs

## Purpose

This file emulates selected x86 AES-NI LLVM intrinsics for Miri. It implements AES encryption/decryption rounds and inverse mix-columns operations for 128-, 256-, and 512-bit vector forms where supported by the intrinsic names.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_aesni_intrinsic` dispatches `llvm.x86.aesni.*` intrinsic names.
- Supported operations include `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, and `aesimc`, with vector-width suffixes for round operations.
- `aes_round` is a helper that transmutes input vectors to arrays of `u128` blocks and applies a provided per-block function.
- The implementation uses `aes::Block` and `aes::hazmat` round functions for AES transformations.

## Control flow

The dispatcher first requires the `aes` target feature and strips the `llvm.x86.aesni.` prefix. Each supported round operation validates a C ABI-compatible intrinsic signature, then calls `aes_round` with a closure implementing the exact AES round semantics.

For normal encryption/decryption rounds, the closure converts little-endian `u128` values to AES blocks and calls `cipher_round` or `equiv_inv_cipher_round`. For last-round variants, it uses a zero key to perform the full hazmat round, undoes the unwanted mix-columns step, and then XORs the actual key. `aesimc` is scalar over one `u128` block and applies `inv_mix_columns`.

`aes_round` asserts matching source/destination sizes, computes the number of 128-bit chunks, transmutes operands into arrays of `u128`, iterates by index, and writes each transformed block to the destination.

## Dependencies

The file depends on `rustc_abi::CanonAbi`, compiler type/layout APIs, Miri operand projection and scalar read/write helpers, and the external `aes` crate's hazmat API.

## Integration points

`x86/mod.rs` delegates names beginning with `aesni.` to this file. Results are returned as `EmulateItemResult::NeedsReturn` when handled, or `NotSupported` for unimplemented AES-NI intrinsics such as `aeskeygenassist`.

## Risks

The implementation depends on `aes::hazmat` functions matching x86 AES instruction semantics. Last-round operations manually undo mix-columns steps, which is correct only if the hazmat round composition remains as documented. `aeskeygenassist` is explicitly unimplemented.

The code assumes vector widths are multiples of 16 bytes and uses assertions for layout invariants. Malformed intrinsic lowering would trip assertions rather than a recoverable unsupported result.

## Test/build signals

There are no local tests. Build and runtime safety come from target-feature checks, signature validation, size assertions, and type transmutation through Miri layouts. Intrinsic coverage is partial by design.
