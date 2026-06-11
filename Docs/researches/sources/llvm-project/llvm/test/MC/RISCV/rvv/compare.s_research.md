# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/compare.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/compare.s`
Purpose: broad compare/mask test matrix for integer RVV compare instructions, including canonical ops and alias rewrites like `vmsgt{,u}.vv` -> `vmslt{,u}.vv` with swapped operands, plus pseudo-expansions for `vmsge{,u}.vx`. Important configuration includes `CHECK-INST`/`CHECK-ENCODING` pairs and multi-instruction expansions where a single source mnemonic becomes compare plus `vmnot`, `vmxor.mm`, `vmandn.mm`, or `vmor.mm`. Integration role: this is the strongest visible test of parser-level pseudo lowering for compare instructions and masked merge semantics. Risks/study notes: alias lowering here is not purely cosmetic; some spellings require synthesized temporary registers and extra instructions, so temporary-register constraints and masked-destination behavior are critical.
