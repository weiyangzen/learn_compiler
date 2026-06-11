# Research: sources/llvm-project/llvm/test/TableGen/RegClassByHwModeCompressPat.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegClassByHwModeCompressPat.td`
Purpose: tests compression/uncompression emission with hw-mode-dependent register classes. Important symbols are `PtrRC`, `NullReg`, instruction pairs `X_MOV*` and `PTR_MOV*`, and `CompressPat` rules; dependency is compress-inst emitter plus `RegClassByHwModeCommon.td`. Integration role: checks generated `compressInst`, `uncompressInst`, and `isCompressibleInst` use hw-mode-indexed register-class tables and mode-dependent null registers. Risk/study note: useful for ABI-sensitive MC transformations where physical-reg membership changes by mode.
