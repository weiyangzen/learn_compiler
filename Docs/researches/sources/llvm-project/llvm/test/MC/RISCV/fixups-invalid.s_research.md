# Research: sources/llvm-project/llvm/test/MC/RISCV/fixups-invalid.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fixups-invalid.s`
- Purpose: rejects unsupported data relocations and oversized symbol-difference immediates in `li`.
- Important symbols/config: `.byte foo` and `.2byte foo` are forbidden; `li a0, CONST` and `li a0, .Lbuf_end - .Lbuf` fail when the computed value exceeds signed 12-bit range.
- Dependencies/integration: mixes generic directive relocation policy with RISC-V pseudo-instruction lowering rules for `li`.
- Risks/study notes: the symbol-difference case is specifically about constants that are numerically known but still outside the immediate envelope accepted by the chosen expansion.
