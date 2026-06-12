# Research: sources/rust/compiler/rustc_target/src/callconv/xtensa.rs

## Purpose
Implements Xtensa ABI classification for function arguments and returns, based on Xtensa ISA/programmer-guide register passing rules.

## Important APIs/Data Structures
Constants define six argument GPRs, four return GPRs, and max in-register sizes. Main helpers are `classify_ret_ty`, `classify_arg_ty`, `compute_abi_info`, and `is_xtensa_aggregate`. It uses `Reg` and `Uniform` casts for aggregate register passing.

## Control Flow
Return classification delegates to argument classification with a four-register budget, then clears stack passing for indirect returns. Argument classification tracks remaining GPRs, accounts for 64-bit alignment pair requirements and 128-bit stack constraints, sends oversized or over-aligned values to the stack, casts small aggregates into integer register shapes, and promotes sub-32-bit integers.

## Dependencies
Depends on `rustc_abi` for layout, size, alignment, and backend representation. Uses `ArgAbi`, `FnAbi`, `Reg`, `Uniform`, and target spec access from the callconv/spec layers.

## Integration Points
Used by Xtensa target specs to produce ABI-compatible LLVM signatures for bare-metal or vendor Xtensa environments.

## Risks
Register accounting must remain exact; off-by-one behavior for alignment padding changes call ABI. Stack versus indirect return adjustment is also target-backend-sensitive.

## Test/Build Signals
Targeted ABI tests should cover aggregate sizes, 64-bit aligned values, 128-bit alignment, exhausted GPRs, ZSTs, and non-Rust ABI forced indirection on Xtensa targets.
