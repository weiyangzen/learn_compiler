# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPeephole.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPeephole.cpp`
Purpose: machine-level peephole optimization that removes redundant `cvta.to.local` around frame-address computations and prefers direct `%SPL`-based local addressing.

Key symbols/configuration: `NVPTXPeephole`, `isCVTAToLocalCombinationCandidate`, `CombineCVTAToLocal`, opcodes `cvta_to_local[_64]`, `LEA_ADDRi[_64]`, frame registers `getFrameRegister` and `getFrameLocalRegister`.

Dependencies/integration: depends on `NVPTXRegisterInfo`, `NVPTXSubtarget`, and post-frame-index elimination form produced by `NVPTXPrologEpilogPass`. Added post-regalloc only under optimization.

Risks: assumes unique virtual-register defs and same-block producer/consumer layout. Erases original LEA only when it has one non-debug use; otherwise duplicate address computations remain.

Study notes: this is one of the few post-regalloc cleanups NVPTX can safely do despite its virtual-register-heavy pipeline.
