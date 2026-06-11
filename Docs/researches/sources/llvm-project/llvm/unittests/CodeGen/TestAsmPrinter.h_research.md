# Research: sources/llvm-project/llvm/unittests/CodeGen/TestAsmPrinter.h

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/TestAsmPrinter.h`
- Purpose: declares the reusable mocked streamer and `TestAsmPrinter` harness.
- Important symbols/config: `MockMCStreamer` overrides pure-virtual `MCStreamer` methods (`emitSymbolAttribute`, `emitCommonSymbol`, `emitZerofill`) and adds gmock hooks for label/value/relocation emissions; `TestAsmPrinter` exposes `create`, `getAP`, `releaseAP`, `getCtx`, `getMS`.
- Dependencies: DWARF enum definitions, `MCStreamer`, gmock, and forward declarations for `AsmPrinter`, `MCContext`, `Target`, `TargetMachine`.
- Integration role: provides the ABI surface other tests consume to observe asm emission behavior without subclassing backend printers directly.
- Risks: mocked surface is partial by design; tests depending on unmocked `MCStreamer` APIs would need extension here.
- Study notes: `create()` returns an `Expected<std::unique_ptr<TestAsmPrinter>>` and uses “empty success means unsupported target” as a skip-friendly convention.
