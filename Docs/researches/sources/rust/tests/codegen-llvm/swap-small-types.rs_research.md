# Research: sources/rust/tests/codegen-llvm/swap-small-types.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `swap_rgb48_manually`, `swap_rgb48`, `swap_rgba64`, `swap_vecs`, `swap_slices`; the file contains 79 FileCheck assertion lines centered on `@swap_rgb48_manually(`, `void @llvm.memcpy.p0.p0.i64({{.+}}, i64 6, i1 false)`, `@swap_rgb48`, `@swap_rgba64`.

## Important APIs/Data Structures
- Named functions: `swap_rgb48_manually`, `swap_rgb48`, `swap_rgba64`, `swap_vecs`, `swap_slices`, `swap_rgb24_slices`, `swap_rgba32_slices`, `swap_string_slices`, `swap_packed_structs`.
- Exported `#[no_mangle]` entry points: `swap_rgb48_manually`, `swap_rgb48`, `swap_rgba64`, `swap_vecs`, `swap_slices`, `swap_rgb24_slices`, `swap_rgba32_slices`, `swap_string_slices`, `swap_packed_structs`.
- Types, aliases, traits, or unions defined locally: `Packed`, `RGB48`, `RGBA64`, `RGB24`, `RGBA32`.
- Intrinsic or LLVM names referenced: `llvm.memcpy.p0.p0.i64`.

## Control Flow
The file exposes focused entry points through `swap_rgb48_manually`, `swap_rgb48`, `swap_rgba64`, `swap_vecs`, `swap_slices`, `swap_rgb24_slices`, plus 3 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::mem::swap`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@swap_rgb48_manually(`, `void @llvm.memcpy.p0.p0.i64({{.+}}, i64 6, i1 false)`, `@swap_rgb48`, `@swap_rgba64`, `@swap_vecs`, `CHECK: ret void`, `@swap_slices`, `void @llvm.memcpy.p0.p0.i64({{.+}}, i64 16, i1 false)`, plus 4 more.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3 -Z merge-functions=disabled`; `only-x86_64`; `ignore-std-debug-assertions (`ptr::swap_nonoverlapping` has one which blocks some optimizations)`. FileCheck signal: 79 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
