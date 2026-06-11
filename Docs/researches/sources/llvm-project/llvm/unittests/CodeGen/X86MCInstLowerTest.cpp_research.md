# Research: sources/llvm-project/llvm/unittests/CodeGen/X86MCInstLowerTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/X86MCInstLowerTest.cpp`
- Purpose: regression test that GOT `MCSymbol` lookup for an external symbol during X86 asm lowering uses the `AsmPrinter` output context, not the `MachineFunction` context.
- Important symbols/config: fixture initializes X86 target machinery, parses a small PIC/large-code-model module, creates separate `MCContext`s for codegen and printer, and builds a manual legacy codegen pipeline in `addPassesToEmitFile()`.
- Dependencies: `TestAsmPrinter`-adjacent concepts but uses a real `MCStreamer`, `MachineModuleInfoWrapperPass`, legacy pass manager, `TargetPassConfig`, and X86 target setup.
- Integration role: guards context separation assumptions in MC lowering, specifically for `MO_ExternalSymbol`/GOT symbol materialization.
- Risks: tightly coupled to X86 PIC large-model codegen and legacy pass-pipeline sequencing; if GOT emission strategy changes, the observable symbol/context behavior may change too.
- Study notes: the key assertion is not about emitted text, but pointer identity across two different `MCContext` instances.
