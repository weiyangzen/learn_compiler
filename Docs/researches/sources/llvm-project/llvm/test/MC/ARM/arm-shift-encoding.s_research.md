# Research: sources/llvm-project/llvm/test/MC/ARM/arm-shift-encoding.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-shift-encoding.s`
Purpose: exercises shift/immediate encoding normalization across memory operands, `pld`, post-index addressing, and data-processing shifter operands. Important config: `-mcpu=cortex-a8`, `armv7`, helpers referenced in comments (`printAddrMode2OffsetOperand`, `printSORegImmOperand`), and edge cases like `lsr #32`, `lsl #0`, `rrx`, `ror #0`; integration role: ties parser, printer, and encoding logic together; risk/study note: many checks verify canonical pretty-printing, not only bytes.
