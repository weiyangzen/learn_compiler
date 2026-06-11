# Research: sources/llvm-project/llvm/test/MC/Mips/macro-saa.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-saa.s`
- Purpose: tests `saa` macro addressing expansion for Octeon+ in 32-bit vs 64-bit modes.
- Key config: runs `-mcpu=octeon+` on `mips` and `mips64`; later switches to `.option pic2`.
- Important symbols: `addiu` vs `daddiu`, `%hi/%lo` vs `%highest/%higher/...`, `%got` / `%got_disp`, scratch `$1`.
- Integration role: validates that memory-form pseudo syntax is lowered to address computation plus real `saa ($reg)`.
- Risks/study notes: PIC lowering differs sharply between 32-bit and 64-bit; the atomic opcode itself is stable while address formation changes.
