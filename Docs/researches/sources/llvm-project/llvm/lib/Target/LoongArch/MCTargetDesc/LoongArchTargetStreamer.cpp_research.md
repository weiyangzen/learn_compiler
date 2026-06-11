# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchTargetStreamer.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchTargetStreamer.cpp`
- Purpose: implements common LoongArch target streamer state and asm-text directive emission.
- Important symbols: `LoongArchTargetStreamer::setTargetABI`, default no-op directive methods, `LoongArchTargetAsmStreamer` overrides.
- Dependencies: `MCStreamer`, formatted output stream.
- Integration role: split between generic state holder (`TargetABI`) and textual `.option` directive printer for assembly output.
- Risks: object streamer and base streamer share method names but not behavior; only asm streamer visibly emits directives.
