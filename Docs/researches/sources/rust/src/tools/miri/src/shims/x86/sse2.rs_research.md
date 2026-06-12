# Research: sources/rust/src/tools/miri/src/shims/x86/sse2.rs

## Purpose
Implements Miri emulation for LLVM x86 SSE2 intrinsics that are not handled by the generic interpreter. It covers packed integer shifts and saturating packs, floating point conversions/comparisons, scalar and packed f64 min/max/compare behavior, and several SSE2 vector arithmetic helpers while preserving x86-specific edge cases such as NaN and signed-zero handling.

## Important APIs/Data Structures
`EvalContextExt::emulate_x86_sse2_intrinsic`, `expect_target_feature_for_intrinsic`, `check_shim_sig_lenient`, `project_to_simd`, `read_scalar`, `read_immediate`, `write_scalar`, and helper calls such as `psadbw`, `shift_simd_by_scalar`, `convert_float_to_int`, `packsswb`, `packuswb`, `packssdw`, `bin_op_simd_float_first`, and `bin_op_simd_float_all`.

## Control Flow
The function strips the `llvm.x86.sse2.` prefix and dispatches on the remaining intrinsic name. Each arm validates the C ABI argument shape, extracts immediate operands where needed, chooses a helper or operation enum, and writes the result into `dest`. Unsupported names return `EmulateItemResult::NotSupported`; handled names finish with `NeedsReturn`.

## Dependencies
Depends on `rustc_abi::CanonAbi`, `rustc_apfloat::ieee::Double`, compiler type/layout APIs, Miri operand/place types, and shared x86 SIMD helper functions from the parent shim module.

## Integration Points
This file plugs into Miri intrinsic dispatch for symbols with the SSE2 LLVM prefix. It integrates with target-feature checking and the interpreter memory/value model, so callers see normal Miri UB diagnostics for invalid pointers, uninitialized operands, or layout mismatches.

## Risks
Risk concentrates in exact x86 semantics: floating point compare predicates, integer saturation boundaries, scalar-lane copy rules, and rounding behavior. Some hardware exception/status differences are intentionally not modeled, so future changes must preserve documented Miri behavior rather than accidentally promising full SSE status-register emulation.

## Test/Build Signals
Build signals are Rust compilation of the Miri crate and x86 intrinsic tests that exercise SSE2 operations. Runtime confidence comes from Miri tests that call `core::arch` SSE2 intrinsics under the required target feature and compare lane-by-lane results, including NaN, overflow, and conversion edge cases.
