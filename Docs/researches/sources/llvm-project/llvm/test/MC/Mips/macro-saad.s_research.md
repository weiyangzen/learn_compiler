# Research: sources/llvm-project/llvm/test/MC/Mips/macro-saad.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-saad.s`
- Purpose: 64-bit-only version of `saa` coverage for `saad`.
- Key config: only `mips64` Octeon+ is tested; includes `.option pic2`.
- Important symbols: `daddiu`, full 64-bit `%highest/%higher/%hi/%lo` sequence, `%got_disp`, scratch `$1`.
- Integration role: verifies memory operand macro lowering for the 64-bit atomic add-doubleword form.
- Risks/study notes: no 32-bit fallback exists here, so this file is effectively validating native 64-bit address materialization around a fixed opcode.
