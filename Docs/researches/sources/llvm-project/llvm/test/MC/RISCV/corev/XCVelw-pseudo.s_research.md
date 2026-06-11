# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-pseudo.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-pseudo.s`
Purpose: tests pseudo-instruction expansion for symbol-addressed `cv.elw`.

Important symbols/configuration: `cv.elw a2, a_symbol` and `cv.elw a3, a_symbol` are expected to expand into local `.Lpcrel_hi*` labels, `auipc`, and `%pcrel_lo(...)` forms.

Dependencies/integration: this is a textual asm-printer expansion test using `llvm-mc` output, not object/disassembly checks. It exercises the pseudo-lowering path for symbol operands.

Risks: depends on exact temporary label numbering and printed expansion format, so even benign pretty-print changes can break it.

Study notes: useful for understanding how non-immediate symbol operands are lowered to PC-relative materialization around a custom load instruction.
