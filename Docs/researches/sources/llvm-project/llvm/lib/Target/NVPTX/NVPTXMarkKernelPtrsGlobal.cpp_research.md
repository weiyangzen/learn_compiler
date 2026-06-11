# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMarkKernelPtrsGlobal.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMarkKernelPtrsGlobal.cpp`
Purpose: marks pointers originating from kernel byval data or integer-to-pointer patterns as global-address-space pointers by inserting addrspacecast pairs, enabling later inference of `.global` accesses.

Key symbols/configuration: `markPointerAsAS`, `markPointerAsGlobal`, `handleIntToPtr`, `markKernelPtrsGlobal`, legacy and new-PM pass wrappers.

Dependencies/integration: uses `getUnderlyingObject`, kernel detection, and NVPTX address-space constants. It runs before `NVPTXLowerArgs` in the IR pipeline for CUDA.

Risks: transformation is intentionally narrow: only generic pointers are rewritten, and `inttoptr` is handled only when all uses are `IntToPtrInst`. The pass returns `true` for any kernel even if no effective change happened.

Study notes: this pass complements argument lowering by propagating more precise pointee space information out of byval aggregates.
