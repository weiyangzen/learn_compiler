# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/BUILD.gn`
Purpose: defines the full AMDGPU backend and aggregate `group("AMDGPU")`. Key symbols: numerous TableGen steps for AMDGPU and R600 subfamilies, including GlobalISel combiners, register bank, pseudo lowering, DFAPacketizer; sources span a very large mix of AMDGPU/GCN/SI/R600 passes, lowering, scheduling, metadata, legalizer/selectors, and utility analyses. Dependencies: target-local sublibs plus Analysis, CodeGen, AsmPrinter, GlobalISel, MIRParser, SelectionDAG, Passes, Target, TargetParser, and several transforms. Integration: one backend target actually encapsulates two related architectures/subtargets. Risks/study: R600 and GCN/SI code coexist here, so backend partitioning should be understood early.
