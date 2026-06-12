# Research: sources/rust/compiler/rustc_target/src/asm/bpf.rs

## Purpose
This file defines BPF inline assembly register classes, 64-bit and 32-bit register aliases, type support, stack-pointer rejection, emission, and overlap relationships.

## Important APIs/Data Structures
- `def_reg_class!` defines `BpfInlineAsmRegClass` with `reg` and `wreg`.
- `supported_types` allows I8/I16/I32/I64 for `reg` and gates I8/I16/I32 for `wreg` on the `alu32` feature.
- `def_regs!` defines r0-r9 and w0-w9 plus error aliases r10/w10 for the stack pointer.
- `BpfInlineAsmReg::emit` prints the canonical register name.
- `overlapping_regs` maps each rN to wN and vice versa.

## Control Flow
The shared inline-asm machinery selects a class, validates allowed types/features, and parses aliases from the generated register table. Emission is direct because there are no modifiers. Overlap reporting ensures 64-bit and 32-bit views of the same BPF register conflict.

## Dependencies
The file depends on `InlineAsmArch`, `InlineAsmType`, `ModifierInfo`, `Symbol`, and `fmt::Write`.

## Integration Points
These definitions are used by BPF `asm!` validation and clobber analysis. The `alu32` feature gate connects register-class type support to BPF target features.

## Risks
- Allowing w-registers without `alu32` would accept operands unsupported by the target.
- r10/w10 must remain rejected because it is the BPF stack pointer.
- Overlap pairs are simple but must stay synchronized with the register table.

## Test/Build Signals
Signals include BPF inline-asm tests for `reg` versus `wreg`, `alu32` gating, stack-pointer rejection, direct emission, and overlap behavior.
