# Research: sources/llvm-project/llvm/lib/Target/X86/X86CompressEVEX.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CompressEVEX.cpp`
- Late machine pass that shrinks EVEX instructions to VEX/legacy or simpler EVEX forms when semantics allow, primarily for code size and decode efficiency.
- Core logic lives in `CompressEVEXImpl`, backed by generated mapping tables from `X86GenInstrMapping.inc`; it rejects masked/L2 forms, high registers that require EVEX, and unsafe immediates, performs opcode-specific immediate rewrites, can turn some NDD/NF forms into older encodings, and recognizes `VPMOV*2M + KMOV -> MOVMSK` patterns.
- Risks and study notes: correctness depends on many encoding-side predicates and custom fixups, so the helper checks are the important reading path; the pass requires `NoVRegs`, annotates conversions via asm-printer flags, and has explicit assertions around APX relocation handling and table sort order.
