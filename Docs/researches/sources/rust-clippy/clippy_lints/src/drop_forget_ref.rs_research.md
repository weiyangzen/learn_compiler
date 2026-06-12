# Research: sources/rust-clippy/clippy_lints/src/drop_forget_ref.rs

## Purpose
Implements `DROP_NON_DROP`, `FORGET_NON_DROP`, and `MEM_FORGET`, checking suspicious or restricted uses of `std::mem::drop` and `std::mem::forget`.

## Important APIs/Data Structures
The pass uses diagnostic names `sym::mem_drop` and `sym::mem_forget`, type queries such as `needs_drop`, `is_copy`, `is_must_use_ty`, and `is_must_use_func_call`. `is_single_call_in_arm` handles an idiomatic match-arm exception.

## Control Flow
`check_expr` matches one-argument call expressions, resolves the callee diagnostic name, and examines the argument type. It early-returns for lints covered elsewhere, references/copy types in ordinary contexts, and `ManuallyDrop` drops. For `drop`, it warns when the type neither needs drop nor is must-use. For `forget`, it emits `MEM_FORGET` for drop-needing types and `FORGET_NON_DROP` otherwise.

## Dependencies
Depends on `clippy_utils` type helpers, rustc HIR call/node APIs, lang items, diagnostic symbols, and type environment queries.

## Integration Points
This pass complements rustc/uplifted lints for dropping references/copy types and avoids duplicating those diagnostics.

## Risks
`needs_drop` is environment-sensitive. The match-arm exception prevents noisy warnings for dropped return values but can hide some suspicious code.

## Test/Build Signals
Tests should cover drop/forget of non-Drop types, Drop types, types with Drop fields, references, Copy values, must-use values, `ManuallyDrop`, and single-call match arms.
