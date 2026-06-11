# Research: sources/llvm-project/llvm/test/MC/AArch64/atomic-acquire-comment.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/atomic-acquire-comment.s`
- Purpose: verifies diagnostic/commentary output from the Apple AArch64 assembler path when LSE atomic acquire semantics are redundant because the destination register is zero.
- Important symbols/configuration: `-triple aarch64-apple-ios -mattr=+lse`; covers many `ldadd*`, `ldclr*`, `ldeor*`, `ldset*`, `ldsmax*`, `ldsmin*`, `ldumax*`, `ldumin*`, and `swp*` forms where destination is `wzr`/`xzr`. Expected output includes the exact trailing comment `acquire semantics dropped since destination is zero`.
- Dependencies: plain `llvm-mc` textual output checked by `FileCheck`; no object/disassembly round-trip here.
- Integration role: locks user-facing assembly pretty-print behavior and optimization note emission for redundant acquire semantics. It also explicitly exempts `cas*`/`casal*`, which should not be rewritten/commented the same way.
- Risks/study notes: this is output-text sensitive rather than encoding-sensitive. The last few checks show the asymmetry clearly: zero as the first register operand is fine and should not trigger the comment; only zero destination operands matter.
