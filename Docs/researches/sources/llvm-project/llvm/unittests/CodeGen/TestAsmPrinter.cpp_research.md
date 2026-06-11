# Research: sources/llvm-project/llvm/unittests/CodeGen/TestAsmPrinter.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/TestAsmPrinter.cpp`
- Purpose: helper implementation for tests that need a real `AsmPrinter` wired to a mocked `MCStreamer`.
- Important symbols/config: `TestAsmPrinter::create()` looks up the target and delegates to `init()`; `init()` creates `TargetMachine`, `MCContext`, initializes object-file lowering, installs `StrictMock<MockMCStreamer>`, creates the target `AsmPrinter`, and sets DWARF version/format.
- Dependencies: `AsmPrinter`, MC context/streamer infrastructure, target registry, object-file lowering, and the mock class declared in `TestAsmPrinter.h`.
- Integration role: reusable test harness for CodeGen/DWARF emission tests that need to inspect streamer calls without running a full assembler pipeline.
- Risks: ownership is subtle: `MS` is raw but transferred into `AsmPrinter` ownership via `unique_ptr<MockMCStreamer>`; tests must not outlive the printer or assume direct `MCStreamer` lifetime control.
- Study notes: the helper intentionally mirrors DWARF generator setup and exposes `setDwarfUsesRelocationsAcrossSections()` for emission-mode toggles.
