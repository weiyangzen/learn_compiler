# Research: sources/rust/compiler/rustc_codegen_llvm/src/builder.rs

## Purpose

`builder.rs` is the LLVM instruction-construction layer for `rustc_codegen_llvm`. It adapts the generic `rustc_codegen_ssa` builder traits to LLVM C API calls, turning MIR/SSA codegen operations into LLVM IR instructions. It also owns several backend-specific call-site behaviors: LLVM operand bundles for EH funclets, CFI/KCFI instrumentation around indirect calls, lifetime intrinsics, branch-weight metadata, load/store metadata, and the coverage `llvm.instrprof.increment` hook.

The file defines a generic builder that can operate over either the full compiler context (`CodegenCx`) or a smaller movable context (`SimpleCx`). The full `Builder` implements `BuilderMethods`, while `SBuilder` exposes a smaller call/load/store/GEP surface for code that only needs the simple context.

## Important APIs and Data Structures

- `GenericBuilder<'a, 'll, CX>` wraps an `llvm::Builder` pointer plus a `GenericCx`; its `Drop` impl disposes the LLVM builder.
- `SBuilder` and `Builder` are type aliases over `GenericBuilder` for `SimpleCx` and `FullCx`.
- `UNNAMED` is the empty C string used for unnamed LLVM instructions.
- `BuilderMethods` implementation covers basic blocks, terminators, arithmetic, casts, comparisons, memory ops, atomics, EH pads, calls, and tail calls.
- `StaticBuilderMethods::get_static` lowers thread-local statics through `llvm.threadlocal.address`.
- Helper methods include `check_call`, `phi`, `call_intrinsic`, `landing_pad`, `callbr`, `cfi_type_test`, `kcfi_operand_bundle`, and `instrprof_increment`.

## Control Flow

Most methods are direct wrappers around LLVM builders, but several paths do more work:

- `build`, `append_block`, `switch_to_block`, and `llbb` manage insertion points and block ownership.
- `call`, `invoke`, and `callbr` validate and bitcast mismatched arguments through `check_call`, add funclet bundles when needed, emit CFI checks or KCFI operand bundles for indirect calls, create the LLVM call instruction, and apply ABI call-site attributes.
- `cfi_type_test` splits control flow into pass/fail blocks for `llvm.type.test`; the fail block aborts and becomes unreachable.
- `checked_binop` prefers canonical `add/sub + icmp` for unsigned add/sub overflow, and uses `llvm.*.with.overflow` intrinsics otherwise.
- `load_operand` handles zero-sized values, immediate scalar loads, scalar-pair loads, metadata for scalar validity/ranges/non-null/alignment, and constants folded out of global initializers.
- `write_operand_repeatedly` selects a debugger-friendly pointer loop at `OptLevel::No` and an index loop otherwise.
- `call_lifetime_intrinsic` changes the LLVM intrinsic signature at LLVM 22, stripping pointer casts before calling lifetime intrinsics.

## Dependencies

This file depends heavily on `rustc_codegen_ssa::traits`, `rustc_codegen_ssa::mir::{operand, place}`, ABI/layout helpers from `rustc_abi`, `rustc_middle`, and `rustc_target`, and the local `crate::llvm` FFI layer. It also calls into local modules for ABI attributes, function ABI extension methods, TypeTree metadata, LLVM utility version checks, sanitizer type IDs, and context helpers.

## Integration Points

`Builder` is the main bridge between generic rustc SSA codegen and LLVM. Other backend modules call it to create IR, while trait consumers in `rustc_codegen_ssa` see a backend-agnostic `BuilderMethods` implementation. `builder::autodiff` and `builder::gpu_offload` are declared as submodules and rely on builder operations. Coverage instrumentation integrates through `instrprof_increment`, and exception handling uses `Funclet` from `common.rs`.

## Risks

The file contains many unsafe LLVM C API calls whose correctness depends on exact type, alignment, and insertion-point invariants. `check_call` masks some mismatches by bitcasting arguments, which is pragmatic but can hide caller-side lowering bugs. Metadata emission must stay conservative: invalid `range`, `nonnull`, `align`, `noundef`, or `nontemporal` metadata can create LLVM miscompiles. CFI/KCFI paths are target- and sanitizer-option sensitive, and call insertion changes control flow by adding abort blocks. LLVM-version-specific lifetime intrinsic handling is another compatibility risk.

## Test/Build Signals

Signals should include successful `rustc_codegen_llvm` build, LLVM IR verifier success, MIR/LLVM codegen tests for arithmetic overflow, atomics, EH, wasm float-to-int casts, branch weights, function calls, CFI/KCFI, and coverage counters. Debug-info stepping tests matter for `write_operand_repeatedly_unoptimized`. Sanitizer and target-specific builders should be exercised on Windows EH, wasm, x86, and targets with non-default global address spaces.
