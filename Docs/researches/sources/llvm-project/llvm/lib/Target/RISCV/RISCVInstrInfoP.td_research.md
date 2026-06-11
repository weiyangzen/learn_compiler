# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoP.td

Source group: `group-006568-fc029d59e0d8`
Grouped report: `Docs/researches/groups/group-006568-fc029d59e0d8_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoP.td`
This TableGen file is the main definition surface for LLVM’s experimental RISC-V `P` packed-SIMD extension. It covers assembler operands, binary encodings, instruction families, pseudo/alias assembly forms, and SelectionDAG patterns that map scalar and packed-vector IR onto `P` instructions.

Important symbols/configuration:
- Immediate operand definitions: `simm8_pli_b`, `simm10_plui`, `simm10_pli_h`, `simm10_pli_w`, and `RISCVUImmPlus1Op` (`uimm4_plus1`/`uimm5_plus1`/`uimm6_plus1`) encode unusual immediate semantics, including “encoded as imm-1” and sign-extended splat-style loads.
- Encoding templates: `RVPLoadImm_i`, `PLI_i`, `PLUI_i`, `RVPWideningBase`, `RVPNarrowingBase`, `RVPPairBase`, and the various shift/binary/unary/ternary subclasses are the structural backbone. Most later instruction defs are thin instantiations of these templates.
- Feature gating is pervasive: `HasStdExtP` is the base predicate; many defs split on `IsRV32` vs `IsRV64`, sometimes with `DecoderNamespace = "RV32Only"`.
- Saturating operations explicitly mark `Defs = [VXSAT]`; load-immediate forms like `PLI_*`/`PLUI_*` are marked `isReMaterializable` and `isAsCheapAsAMove`.
- Codegen-facing custom DAG nodes and helpers (`riscv_addd`, `riscv_nsrl`, `RISCVBuildPairGPRVec`, `IncImm`, `BuildGPRPair`) connect IR/legalized DAG shapes to packed instructions.

Dependencies/integration role:
- Relies heavily on base RISCV TableGen infrastructure not shown here: `RVInst*`, `RVInstRBase`, `RVInstIBase`, operand classes like `GPRPairRV32`, opcodes like `OPC_OP_IMM_32`, and pattern helpers like `PatGprGpr`.
- Integrates three layers at once: MC/asm encoding-decoding, instruction selection patterns, and alias/canonical spelling behavior.
- RV32 “pair” support is especially important: many 64-bit packed behaviors are represented using `GPRPairRV32`, with comments pointing to custom lowering/isel handling.

Risks:
- The file is explicitly tied to an unratified experimental extension, so encoding and mnemonic churn is a real maintenance risk.
- The template fan-out is large; RV32/RV64, widening/narrowing, pair/non-pair, and immediate/register variants are easy to let drift semantically.
- Several immediates have non-obvious encoding rules (`Plus1`, split bit placement, signed-but-splatted semantics), so assembler/parser and codegen bugs can hide in operand plumbing.
- Many instructions depend on tied operands, early semantic comments, or canonical alias printing; regressions can appear in asm/disasm even when encodings remain correct.

Study notes:
- Read this file top-down by abstraction level: operands, encoding templates, concrete instruction defs, aliases, then DAG patterns.
- For understanding a mnemonic family, trace the instantiation back to its template rather than reading each `def` in isolation.
- The most valuable split is RV64 scalar-packed operations versus RV32 pair-based emulation, because they use different register classes and pattern paths.
