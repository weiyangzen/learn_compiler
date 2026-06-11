# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Transforms/IPO/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Transforms/IPO/BUILD.gn`
Purpose: defines `LLVMipo`. Key symbols: large set of whole-program/interprocedural passes including inlining, attributor, function import, devirt, sample profile, OpenMPOpt, bitcode embedding, and instrumentor pieces. Dependencies: Analysis, bitcode IO, Frontend/OpenMP, IR, IRReader, Linker, Object, ProfileData, Support, TargetParser, AggressiveInstCombine, InstCombine, Instrumentation, Scalar, Utils, Vectorize. Integration: core interprocedural optimization library used by Passes, LTO, tools, and transforms. Risks/study: many subsystems meet here; separate inlining/import/devirt/profile paths when studying.
