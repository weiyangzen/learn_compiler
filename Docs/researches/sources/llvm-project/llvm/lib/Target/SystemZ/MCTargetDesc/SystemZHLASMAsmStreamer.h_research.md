# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZHLASMAsmStreamer.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZHLASMAsmStreamer.h`
Purpose: declares the HLASM text streamer and its MCStreamer overrides. Important symbols/configuration: fixed HLASM layout constants, buffered output via `raw_string_ostream OS` into `Str`, formatted sink `FOS`, embedded `MCAssembler`, verbose comment buffers, and overrides for `emitBytes`, alignments, labels, raw text, values, and `finishImpl`. Dependencies/integration: owns `MCInstPrinter`, `MCCodeEmitter`, and `MCAsmBackend` enough to register symbols and inherit backend auto-padding behavior; constructor also forces temp labels to use names and wires instruction comments when verbose assembly is enabled. Risks/study notes: several object-ish directives are stubbed (`emitCommonSymbol`, `emitZerofill`), so support is intentionally partial and coupled to the surrounding z/OS lowering strategy.
