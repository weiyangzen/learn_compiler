# Research: sources/rust/tests/codegen-llvm/swap-large-types.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `swap_basic`, `swap_std`, `swap_slice`, `swap_1kb_slices`, `swap_big_aligned`; the file contains 45 FileCheck assertion lines centered on `@swap_basic`, `@swap_std`, `@swap_slice`, `@swap_1kb_slices`.

## Important APIs/Data Structures
- Named functions: `swap_basic`, `swap_std`, `swap_slice`, `swap_1kb_slices`, `swap_big_aligned`.
- Exported `#[no_mangle]` entry points: `swap_basic`, `swap_std`, `swap_slice`, `swap_1kb_slices`, `swap_big_aligned`.
- Types, aliases, traits, or unions defined locally: `BigButHighlyAligned`, `KeccakBuffer`, `OneKilobyteBuffer`.
- Intrinsic or LLVM names referenced: `llvm.memcpy`.

## Control Flow
The file exposes focused entry points through `swap_basic`, `swap_std`, `swap_slice`, `swap_1kb_slices`, `swap_big_aligned`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::mem::swap`, `std::ptr::{copy_nonoverlapping, read, write}`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@swap_basic`, `@swap_std`, `@swap_slice`, `@swap_1kb_slices`, `@swap_big_aligned`, `void @llvm.memcpy`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `only-x86_64`. FileCheck signal: 45 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
