# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/abi.rs

## Purpose

This file adapts ABI and safety concepts to the next-solver interner. It defines function safety, implements rustc-type-ir's inherent safety API, and makes `ExternAbi` and `Safety` participate in folding, visiting, and relation checks.

## Important APIs/Data Structures

- `Safety` is a two-variant enum: `Unsafe` and `Safe`.
- `Relate<DbInterner>` for `Safety` reports `TypeError::SafetyMismatch` when expected and found values differ.
- `rustc_type_ir::inherent::Safety` for `Safety` provides `safe`, `unsafe_mode`, `is_safe`, and `prefix_str`.
- `ExternAbi` implements `TypeVisitable`, `TypeFoldable`, and `Relate` for `DbInterner`.

## Control Flow

Safety relation compares the two safety values and either returns the common value or a mismatch error. ABI relation does the same for `ExternAbi`, returning `AbiMismatch` on inequality. ABI visiting and folding are no-ops because ABI values do not contain nested solver types.

## Dependencies

- Uses `rustc_abi::ExternAbi`.
- Uses rustc-type-ir folding, visiting, relating, and type-error traits.
- Depends on local `DbInterner` from the next-solver interner module.

## Integration Points

- Function signature kinds use `Safety` and `ExternAbi` as part of solver-visible function types.
- MIR lowering and closure lowering use `Safety::Safe` when constructing unclosure signatures.
- Type relation and trait solving compare function signatures through these relation implementations.
- Display code can use `prefix_str` for unsafe function types.

## Risks

- ABI and safety are treated as exact-match fields; future coercion or compatibility rules would need explicit relation changes.
- `ExternAbi` has no nested type data, so no-op folding is correct only as long as ABI remains a simple value.
- Mismatches are reported at type relation time, so callers must preserve expected/found ordering for good diagnostics.

## Test/Build Signals

- Function pointer, extern function, and unsafe function tests exercise these relation paths.
- `function_with_extern_c_abi` in MIR evaluation tests is an integration signal.
- Type-checking failures should surface `AbiMismatch` or `SafetyMismatch` rather than generic relation errors.
