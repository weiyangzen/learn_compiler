# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFStreamer.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFStreamer.cpp`
- Purpose: custom `MCELFStreamer` that enforces prefixed-instruction alignment rules and emits helper labels/relocs for GOT-to-PC-relative link-time optimizations.
- Important symbols: `PPCELFStreamer`, `emitPrefixedInstruction`, `emitInstruction`, `emitLabel`, `emitGOTToPCRelReloc`, `emitGOTToPCRelLabel`, `isPartOfGOTToPCRelPair`, and `createPPCELFStreamer`.
- Dependencies: assembler/code-emitter infrastructure, PowerPC MC emitter predicates, ELF relocation constants, and source-location tracking.
- Integration: this hooks the emission path after assembly parsing/encoding but before final object writing. It can inject a nop via `emitCodeAlignment(Align(64), ..., 4)` so 8-byte prefixed instructions never straddle 64-byte boundaries.
- Risks: label handling tracks only the last emitted label, so correctness depends on the expected local emission pattern around aligned prefixed instructions. GOT-to-PCREL pair detection assumes the last operand is a symbol-ref expr with `S_PCREL_OPT`.
- Study notes: the special relocation sequence is intentionally split: the prefixed producer gets a label immediately after it, and the consumer gets a `.reloc label-8, R_PPC64_PCREL_OPT, .-(label-8)` entry.
