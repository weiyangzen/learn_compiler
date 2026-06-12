# Research: sources/rust/src/tools/miri/src/shims/aarch64.rs

## Purpose

`shims/aarch64.rs` emulates selected LLVM AArch64 intrinsics used by Rust/stdarch when no MIR body exists. It handles NEON pairwise max/add/widening-add/table-lookup operations and ARM CRC32/CRC32C instructions.

## Important APIs/Data Structures

- `EvalContextExt::emulate_aarch64_intrinsic` dispatches `llvm.aarch64.*` symbols.
- Supported NEON names include `neon.umaxp.v16i8`, `neon.addp.*`, `neon.uaddlp.*`, and `neon.tbl1.v16i8`.
- CRC names include `crc32b/h/w/x` and `crc32cb/ch/cw/cx`.
- `compute_crc32` from `shims::math` performs polynomial CRC computation.

## Control Flow

The dispatcher strips the `llvm.aarch64.` prefix and matches the suffix. NEON vector operations validate signatures leniently, project SIMD operands and destination, assert expected lane counts/layouts, iterate lanes, read lane scalars/immediates, compute the result, and write each destination lane.

`umaxp` takes adjacent-pair maxima from left then right vectors. `addp` concatenates two vectors and wrapping-adds adjacent pairs. `uaddlp` takes one input vector, widens adjacent unsigned lanes, and writes half as many wider results. `tbl1` uses byte indices to select from a 16-byte table, writing zero for out-of-range indices.

CRC intrinsics require the `crc` target feature, choose bit width and polynomial by intrinsic name, read accumulator/data operands, compute CRC, and write a `u32` result.

## Dependencies

The file depends on rustc ABI and type-callconv metadata, MIR `BinOp`, target feature checking from helpers, SIMD projection APIs, scalar/immediate reads and writes, and `compute_crc32`.

## Integration Points

The foreign-item shim layer calls this module for AArch64 LLVM intrinsic symbols. It is part of platform-specific stdarch support and interacts with target-feature enforcement via `expect_target_feature_for_intrinsic`. SIMD operations share the interpreter's vector projection and scalar arithmetic machinery.

## Risks

Many invariants are asserted rather than surfaced as recoverable errors because stdarch/rustc should only generate valid signatures. If LLVM intrinsic signatures change, assertions can fail. CRC handling notes that invalid high bits would panic in `compute_crc32`, though normal stdarch use cannot trigger it. The implementation covers only the listed AArch64 intrinsics; unsupported names fall through.

## Test/Build Signals

Tests should execute stdarch AArch64 NEON operations under Miri, including lane-count variants for pairwise add/max/widening add/table lookup, and CRC intrinsics with and without the target feature. Cross-target build coverage is needed because this file is only meaningful for AArch64-targeted intrinsic calls.
