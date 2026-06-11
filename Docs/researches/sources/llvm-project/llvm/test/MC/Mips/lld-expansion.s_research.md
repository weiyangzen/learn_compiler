# Research: sources/llvm-project/llvm/test/MC/Mips/lld-expansion.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/lld-expansion.s`
- Purpose/config/deps/integration: MC disassembly/relocation test for `lld` pseudo expansion on `mips64` vs `mips64r6`, driven by `llvm-mc | llvm-objdump | FileCheck`. It covers stack-relative immediates, very large absolute offsets, symbol/symbol+offset forms, base-register forms, and `.option pic2` GOT-based lowering; key relocations are `R_MIPS_HIGHEST/HIGHER/HI16/LO16` and `R_MIPS_GOT_DISP`.
- Risks/study notes: R6 often rewrites memory operands into address materialization plus `lld 0($reg)`, so this is sensitive to heuristic changes around immediate ranges and temp-register use. Good study file for how non-PIC vs PIC addressing and legacy vs R6 instruction sets diverge.
