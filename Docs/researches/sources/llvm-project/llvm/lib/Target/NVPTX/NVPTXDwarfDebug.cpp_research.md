# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXDwarfDebug.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXDwarfDebug.cpp`
- Purpose: NVPTX-specific DWARF/debug-line customization, especially PTX enhanced lineinfo and cuda-gdb compatibility.
- Important symbols/configuration: hidden flag `-line-info-inlined-at`, constructor settings (`inline strings`, `no ranges`, `sections as references`, DWARF v2, no accel tables), `isEnhancedLineinfo`, `recordTargetSourceLine`, `initializeTargetDebugInfo`, `shouldAttachCompileUnitRanges`, `shouldResetBaseAddress`, `adjustExpressionForTarget`, `addTargetVariableAttributes`.
- Dependencies: base `DwarfDebug`, `NVPTXSubtarget`, MC streamer/context, debug metadata classes, NVPTX DWARF address-space constants.
- Integration role: called by `NVPTXAsmPrinter::createDwarfDebug`; emits PTX `.loc` directives, including `inlined_at`/`function_name` extensions when PTX ISA and emission mode allow.
- Risks: behavior depends on `tuneForGDB()`, PTX version >= 7.2 for enhanced lineinfo, and exact debug emission kind. Address-class extraction mutates DI expressions only for cuda-gdb mode.
- Study notes: the `EmittedInlinedAtLocs` cache prevents repeated parent-chain `.loc` emission; the file comments explain the mapping from PTX enhanced lineinfo to conceptual DWARF inline-context encoding.
