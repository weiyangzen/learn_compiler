# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86BaseInfo.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86BaseInfo.h`
- Purpose: defines X86 MC-layer enums, flags, helpers, and instruction metadata decoding used across backend, printer, and encoder code.
- Important symbols: memory operand slot constants, rounding/prefix enums, `CondCode`, macro-fusion classifiers, branch-alignment enums, segment-override encodings, `X86II::TOF` operand flags, extensive `TSFlags` bitfield definitions, and helpers like `getMemoryOperandNo`, `getOperandBias`, `isPrefix`, `getSizeOfImm`, register classification helpers, and `needSIB`.
- Integration role: this header is the shared semantic contract for X86 MC consumers; many files in this subset inspect `TSFlags` through these helpers instead of duplicating encoding knowledge.
- Risks/study notes: the header is effectively ABI for internal X86 MC code. Any enum reorder or TSFlag reinterpretation would ripple widely. Many helpers assume generated opcode/register ranges are contiguous and enforce that with `static_assert`s.
