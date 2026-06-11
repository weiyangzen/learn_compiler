# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/GlobalISel/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/GlobalISel/BUILD.gn`
Purpose: builds `LLVMGlobalISel`, LLVM’s generic GlobalISel framework. Key symbols: legalizer/selector/builder infrastructure, combiners, call lowering, register bank selection, CSE, and machine IR helpers. Dependencies: config headers, `Analysis`, `CodeGen`, `IR`, `MC`, `Support`, `Target`, `Transforms/Utils`. Integration: shared by targets opting into GlobalISel paths. Risks/study: coupling to both generic CodeGen and target hooks is high; focus on `IRTranslator`, `LegalizerInfo`, `InstructionSelect`, and combiner helpers.
