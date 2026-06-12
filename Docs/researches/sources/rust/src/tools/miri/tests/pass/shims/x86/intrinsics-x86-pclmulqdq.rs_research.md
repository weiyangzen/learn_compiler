# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-pclmulqdq.rs
## Purpose
This run-pass test validates Miri's shim for the PCLMULQDQ carry-less multiplication intrinsic `_mm_clmulepi64_si128`. It compiles with `-C target-feature=+pclmulqdq`, checks feature detection, and verifies all four 64-bit lane-selection immediate modes for one pair of 128-bit inputs.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- The central helper is `clmulepi64_si128<const IMM8: i32>((u64, u64), (u64, u64)) -> (u64, u64)`.
- The helper transmutes `[u64; 2]` into `__m128i`, calls `_mm_clmulepi64_si128::<IMM8>`, then transmutes the result back to `[u64; 2]`.
- Tested immediates are `0x00`, `0x01`, `0x10`, and `0x11`, covering low-low, high-low, low-high, and high-high source lane combinations.

## Control Flow
`main()` asserts `is_x86_feature_detected!("pclmulqdq")`, defines two 128-bit values as `(u64, u64)` tuples, and calls the generic helper four times under `unsafe`. Each call compares the two-limb carry-less product against a fixed expected tuple.

## Dependencies
- Requires `//@only-target: x86_64 i686` and `//@compile-flags: -C target-feature=+pclmulqdq`.
- Depends on `std::arch` for `__m128i` and `_mm_clmulepi64_si128`.
- Uses `core::mem::transmute` locally for register packing and unpacking.
- No external fixtures or project helpers are used.

## Integration Points
This file is a compact PCLMULQDQ regression in Miri's x86 shim tests. It connects const-generic intrinsic immediates, vector transmutation, runtime feature detection, and carry-less multiplication result modeling in one source file.

## Risks
- Carry-less multiplication is not integer multiplication; implementing it with normal arithmetic would produce wrong products.
- The immediate operand selects 64-bit halves of both inputs. Swapping tuple lane order or interpreting immediate bits incorrectly would fail only some of the four cases.
- The helper hides vector packing details behind tuple inputs, so future edits must preserve the `[u64; 2]` to `__m128i` lane mapping.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686` with PCLMULQDQ enabled.
- Expected runtime signal: feature detection succeeds and the four fixed tuple comparisons pass.
- Failures indicate incorrect PCLMULQDQ feature detection, lane selection, carry-less product calculation, or result lane ordering.
