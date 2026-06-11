# Research: sources/llvm-project/llvm/test/MC/Mips/macro-li.d.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-li.d.s`
- Purpose: tests `li.d` macro expansion for loading double-precision bit patterns into GPRs and FPRs across O32/N32/N64 and PIC/non-PIC.
- Key config: broad matrix over ABI, PIC, and CPU; O32 special-cases MIPS32r2 for `mthc1`.
- Important symbols: literal pools in `.rodata` with `.8byte`, temporary labels, `%hi/%lo` vs `%highest/%higher/...`, `%got`, `ldc1`, `dmtc1`, `mtc1/mthc1`.
- Integration role: validates both constant folding for encodable doubles (`0`, `1.0`, `1.5`, `2.5`) and literal-pool fallback for general values.
- Risks/study notes: O32 GPR form uses paired 32-bit regs, whereas N32/N64 use single 64-bit moves; FPR path depends on ISA support (`mthc1` vs `dmtc1`).
