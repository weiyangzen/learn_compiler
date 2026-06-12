# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/amx.rs

## Purpose
This file implements unstable x86_64 AMX tile intrinsics for tile configuration, tile memory movement, integer/BF16/FP16/FP8/TF32 tile dot products, complex FP16 tile multiply, MOVRS tile loads, and AMX-to-AVX512 row movement/conversion.

## Important APIs/Data Structures
- Tile configuration APIs: `_tile_loadconfig`, `_tile_storeconfig`, and `_tile_release`.
- Tile memory APIs: `_tile_loadd`, `_tile_stream_loadd`, `_tile_stored`, `_tile_zero`, `_tile_loaddrs`, and `_tile_stream_loaddrs`.
- Dot-product APIs include `_tile_dpbf16ps`, `_tile_dpbssd`, `_tile_dpbsud`, `_tile_dpbusd`, `_tile_dpbuud`, `_tile_dpfp16ps`, `_tile_dpbf8ps`, `_tile_dpbhf8ps`, `_tile_dphbf8ps`, `_tile_dphf8ps`, and `_tile_mmultf32ps`.
- Complex APIs: `_tile_cmmimfp16ps` and `_tile_cmmrlfp16ps`.
- Row conversion/movement APIs return `__m512`, `__m512h`, `__m512bh`, or `__m512i`, including `_tile_cvtrowd2ps`, immediate-row variants ending in `i`, `_tile_cvtrowps2ph*`, `_tile_cvtrowps2bf16*`, `_tile_movrow`, and `_tile_movrowi`.
- Tile register selectors are const-generic immediates constrained to 3 bits; immediate row selectors are constrained to 6 bits.

## Control Flow
Each public function is a direct unsafe wrapper around an LLVM AMX intrinsic. The wrapper validates tile and row immediates with `static_assert_uimm_bits!`, casts tile IDs to `i8`, and passes pointers, strides, or row numbers through. Target-feature annotations split the APIs by AMX subfeature: `amx-tile`, `amx-bf16`, `amx-int8`, `amx-fp16`, `amx-complex`, `amx-fp8`, `amx-movrs`, `amx-tf32`, and `amx-avx512,avx10.2`.

## Dependencies
- Imports `crate::core_arch::{simd::*, x86::*}` for vector return types and conversions such as `.as_m512()`, `.as_m512h()`, `.as_m512bh()`, and `.as_m512i()`.
- Declares many LLVM externs under `unsafe extern "C"` for tile configuration, load/store, dot products, row conversion, and movement.
- Test builds use `stdarch_test::assert_instr`; some `assert_instr` annotations are disabled on Apple vendor targets.

## Integration Points
The module is x86_64-only and exposes unstable APIs under `x86_amx_intrinsics`. It integrates with the core x86 vector type system when tile rows are moved into AVX512 registers. Correct use also depends on OS support for AMX state management, typically coordinated with XSAVE/XCR0 setup outside this file.

## Risks
- All APIs are unsafe because tile state, configured palettes, memory pointers, strides, and OS-enabled AMX state must be valid or hardware faults can occur.
- AMX subfeatures are fine-grained; using the wrong target-feature gate would produce illegal instructions on partial-AMX hardware.
- Immediate tile IDs and row IDs are architectural operands, so bit-width validation is critical.
- Tests appear mostly codegen-oriented rather than full semantic matrix tests because executing AMX requires specific hardware and OS enablement.
- Apple-vendor conditional instruction assertions indicate assembler or toolchain differences for newer AMX mnemonics.

## Test/Build Signals
The strongest build signals are successful compilation of the unstable wrappers and `assert_instr` lowering to mnemonics such as `ldtilecfg`, `sttilecfg`, `tileloadd`, `tilestored`, `tilezero`, `tdpbf16ps`, `tdpbssd`, `tdpfp16ps`, FP8 dot products, MOVRS loads, TF32 multiply, and row conversion instructions. Runtime semantic coverage is constrained by AMX hardware and OS availability.
