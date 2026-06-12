# Research: sources/rust/compiler/rustc_codegen_llvm/src/va_arg.rs

## Purpose

`va_arg.rs` emits LLVM IR for Rust's C variadic `va_arg` operation across target ABIs. It avoids LLVM's generic `va_arg` instruction for targets where ABI-specific list layout, register save areas, alignment, endian adjustment, or indirect passing must be modeled manually.

## Important APIs and Data Structures

- `emit_va_arg` selects the implementation based on `Arch`, target environment, ABI name, endian, and type size/layout.
- Generic pointer-list helpers include `round_up_to_alignment`, `round_pointer_up_to_alignment`, `emit_direct_ptr_va_arg`, and `emit_ptr_va_arg`.
- ABI-specific emitters cover AArch64 AAPCS, PowerPC, s390x, x86_64 SysV, Hexagon musl and bare-metal, and Xtensa.
- Local enums `PassMode`, `SlotSize`, `AllowHigherAlign`, and `ForceRightAdjust` parameterize pointer-list ABI behavior.
- `copy_to_temporary_if_more_aligned` handles x86_64 SysV register-save alignment mismatches.

## Control Flow

Generic pointer-list handling loads the current list pointer, optionally rounds it to the target alignment, advances the list by a slot-rounded size, and loads either the direct value or an indirect pointee. Big-endian right-adjustment can move the read address inside a slot.

ABI-specific emitters build explicit basic blocks. AAPCS, PowerPC, s390x, x86_64 SysV, Hexagon musl, and Xtensa decide between register-save and overflow/stack areas, update counters or pointers, then join with PHI nodes. x86_64 SysV classifies scalar and scalar-pair layouts into GP/FP register counts, handles split GP/FP pairs with temporaries, and falls back to overflow memory when registers do not fit. The final `emit_va_arg` match selects direct, indirect, fallback LLVM instruction, or explicit `bug!` for unsupported/custom targets.

## Dependencies

The file depends on rustc ABI/layout data, target architecture/env/ABI enums, `Builder` methods, codegen-SSA traits and memory flags, `OperandRef`, integer predicates, and `LayoutLlvmExt`. It relies on target data layout for pointer size/alignment and endian behavior.

## Integration Points

This is called from MIR/codegen handling of C variadic argument access. It must stay consistent with rustc's `VaArgSafe` restrictions, target ABI definitions, Clang/GCC behavior, and builder operations for blocks, loads, stores, pointer arithmetic, calls to `llvm.ptrmask`, PHI nodes, allocas, and memcpy.

## Risks

ABI drift is the central risk. Each target has distinct `va_list` layout, register limits, slot sizes, alignment rules, and endian placement. Incorrect pointer advancement can corrupt all subsequent varargs. Some paths rely on `VaArgSafe` limiting types to scalar/small values; expanding that trait without updating this file can break ABI correctness. Unsupported targets intentionally panic or use LLVM fallback only for unstable combinations.

## Test and Build Signals

Signals include cross-target codegen tests for C variadics, ABI comparison against Clang/GCC for representative scalar and pointer types, big-endian tests for right-adjusted slots, x86_64 SysV scalar-pair tests, AArch64/PowerPC/s390x register overflow tests, Hexagon/Xtensa target tests, and LLVM verifier-clean IR with correct PHI and load alignments.
