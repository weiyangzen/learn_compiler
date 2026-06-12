# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sse4a.rs

## Purpose
This file implements AMD SSE4a intrinsics for bit-field extract/insert on 128-bit integer vectors and non-temporal scalar stores from SSE registers.

## Important APIs/Data Structures
- `_mm_extract_si64(x, y)` and `_mm_insert_si64(x, y)` use control information supplied in a second `__m128i`.
- `_mm_extracti_si64<const LEN, const IDX>` and `_mm_inserti_si64<const LEN, const IDX>` expose immediate-control forms with 6-bit length and index constraints.
- `_mm_stream_sd` and `_mm_stream_ss` write the low scalar `f64` or `f32` lane to memory using non-temporal stores.
- The main vector types are `__m128i`, `__m128d`, and `__m128`.

## Control Flow
The extract/insert wrappers call LLVM `extrq` and `insertq` intrinsics directly. Immediate forms validate `LEN` and `IDX` with `static_assert_uimm_bits!(..., 6)` before passing them as `u8` controls. Streaming stores extract the low lane from the source vector and pass the pointer/value to LLVM non-temporal store intrinsics.

## Dependencies
- Imports `crate::core_arch::{simd::*, x86::*}`.
- Uses LLVM externs for `llvm.x86.sse4a.extrq`, `extrqi`, `insertq`, `insertqi`, `movnt.sd`, and `movnt.ss`.
- Test builds use `stdarch_test::assert_instr`.

## Integration Points
This module supplies the x86 SSE4a namespace and is relevant on targets that expose AMD SSE4a. It integrates with the shared stdarch test harness through `#[simd_test(enable = "sse4a")]` and instruction assertions.

## Risks
- Pointer-based streaming stores are unsafe; callers must provide valid, suitably aligned/dereferenceable destinations according to the instruction contract.
- Immediate extract/insert forms are sensitive to 6-bit length/index interpretation.
- SSE4a is vendor-specific, so runtime availability and test-host coverage can be narrower than Intel SSE4.1/4.2 paths.

## Test/Build Signals
The file has tests for extract, immediate extract, insert, immediate insert, and streaming scalar stores. `assert_instr` checks `extrq`, `insertq`, `movntsd`, and `movntss`; passing `#[simd_test(enable = "sse4a")]` confirms both codegen and basic semantic behavior.
