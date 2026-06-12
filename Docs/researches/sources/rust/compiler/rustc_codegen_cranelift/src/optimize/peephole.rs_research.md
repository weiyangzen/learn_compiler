# Research: sources/rust/compiler/rustc_codegen_cranelift/src/optimize/peephole.rs

## Purpose
This file contains small, local peephole recognizers that inspect already-built Cranelift IR during lowering.

## Important APIs/Data Structures
`maybe_unwrap_bool_not` recognizes the lowering pattern for boolean `Not`: `icmp_imm equal arg, 0`. `maybe_known_branch_taken` recognizes constant integer conditions and reports whether a branch is statically known. Both inspect `FunctionBuilder`, `ValueDef`, `InstructionData`, `Opcode`, and `IntCC`.

## Control Flow
Each helper checks whether a value is the first result of an instruction. It then pattern matches the defining instruction and returns either optimized metadata or the conservative fallback.

## Dependencies
The file depends on Cranelift IR instruction data and the frontend `FunctionBuilder`.

## Integration Points
Branch lowering and boolean expression lowering can use these helpers to avoid redundant negations or simplify known constant branches before Cranelift's later optimizer runs.

## Risks
The helpers depend on exact lowering shapes. If boolean `Not` lowering changes, `maybe_unwrap_bool_not` silently stops recognizing it. They are intentionally conservative and should not rewrite values directly.

## Test/Build Signals
Tests that compile boolean negation in branch conditions and constant branch conditions are useful. The safest signal is identical semantics with cleaner generated CLIF when `--emit=llvm-ir`-style CLIF output is requested.
