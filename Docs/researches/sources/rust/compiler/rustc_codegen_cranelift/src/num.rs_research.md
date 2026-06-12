# Research: sources/rust/compiler/rustc_codegen_cranelift/src/num.rs

## Purpose
This file lowers scalar numeric MIR binary operations for booleans, integers, floats, and pointers to Cranelift IR.

## Important APIs/Data Structures
Important APIs include `codegen_binop`, `codegen_int_binop`, `codegen_checked_int_binop`, `codegen_saturating_int_binop`, `codegen_float_binop`, `codegen_float_min`, and `codegen_float_max`. Helpers map MIR `BinOp` to `IntCC` and construct `CValue` results.

## Control Flow
`codegen_binop` first handles comparisons and three-way compare, then dispatches by operand type. Integer operations handle i128 through `codegen_i128`, regular arithmetic through Cranelift instructions, checked arithmetic through explicit overflow detection, and saturation by selecting min/max on overflow. Float operations use Cranelift or f16/f128 helper calls and libc-style remainder calls. Pointer operations distinguish thin and fat pointers.

## Dependencies
It depends on the local prelude, `codegen_f16_f128`, `codegen_i128`, type sign/min/max helpers from common code, and Cranelift integer/float comparison and arithmetic opcodes.

## Integration Points
The module is called from MIR rvalue lowering and SIMD scalarized arithmetic. It returns `CValue` instances matching rustc layouts, including scalar pairs for checked arithmetic.

## Risks
Unchecked integer overflow trapping is marked FIXME. Float f16/f128 lowering is partially delegated to helper workarounds. Fat pointer ordering compares metadata after pointer equality, which must stay aligned with Rust semantics. NaN handling for min/max deliberately avoids Cranelift's propagating behavior.

## Test/Build Signals
Arithmetic MIR tests, checked/saturating operations, pointer comparison tests, f16/f128 tests, and NaN-sensitive float min/max cases are the main signals. Cranelift verifier failures can indicate type-width mismatches in generated arithmetic.
