# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLBTInstrInfo.td

Source group: `group-006523-6d5da9b44aef`
Grouped report: `Docs/researches/groups/group-006523-6d5da9b44aef_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLBTInstrInfo.td`

- Purpose: concrete TableGen instruction list for the LoongArch LBT extension, covering SCR moves, jump/state ops, arithmetic/rotate/carry helpers, x86/ARM translation-style helpers, and LA64-only variants.
- Important symbols/configuration: the whole file is gated by `Predicates = [HasExtLBT]`, with an inner `Predicates = [IsLA64]` block for 64-bit-only forms. It uses shared generic classes (`ALU_2R`, `ALU_3R`, `ALU_2RI5/6`, `LOAD_2RI12`, `STORE_2RI12`, `FP_CONV`, `FP_ALU_3R`) plus LBT-specific formats from `LoongArchLBTInstrFormats.td` such as `FmtGR2SCR`, `FmtJISCR`, `NoDstFmt*`, and `FmtMFTOP`.
- Dependencies: depends directly on the LBT format file and indirectly on generic LoongArch instruction-format/type infrastructure. `mayLoad`/`mayStore` are selectively overridden for `LDL_*`, `LDR_*`, `STL_*`, `STR_*`. The x86- and ARM-prefixed defs suggest interface points for binary translation or flag-manipulating assist instructions, but only the visible opcode defs are specified here.
- Integration role: supplies the opcode inventory for the LBT feature. The format file gives the binary layout; this file binds actual opcodes and feature guards so assembler/disassembler/codegen components can recognize and emit extension instructions.
- Risks: many defs intentionally have `(outs)` despite architectural side effects, matching the format-file comment; if any of these instructions start participating in ordinary scheduling/dataflow, missing explicit flag dependencies could become a correctness hazard. Another risk is split feature coverage: some related instruction families gain `_D` forms only under `IsLA64`, so selection/assembly paths must respect subtarget width.
- Study notes: group the file by intent rather than source order: core SCR/top/jump ops, arithmetic/carry/rotate/load-store, then x86 emulation-like ops, ARM emulation-like ops, then LA64 extensions. The opcode naming is systematic enough that comparing `_B/_H/_W/_D` suffix coverage quickly reveals which families are byte/half/word/dword scalable and which are not.
