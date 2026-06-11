# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/weaken-all.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/weaken-all.s`
- Purpose: Tests `llvm-objcopy --weaken` by checking that all external definitions become `WeakDef`, while locals remain unchanged and pre-existing weak definitions stay weak. It spans text and const sections with local, global, weak, and weak-global symbols.
- Dependencies/integration/risk/study notes: Key directives are `.globl`, `.weak_definition`, and the sorted-symbol readback. The risk area is symbol-class filtering: tools must weaken externals only, not local section symbols.
