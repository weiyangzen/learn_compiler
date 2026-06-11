# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/IR/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/IR/BUILD.gn`
Purpose: defines `LLVMCore`, the main LLVM IR library. Key symbols/config: public deps expose `llvm-config` and generated IR tablegen outputs; deps include `IntrinsicImpl`, BinaryFormat, Remarks, Support, TargetParser; sources span core IR entities, pass managers, diagnostics, metadata, debug info, verifier, intrinsics, contexts, and utilities. Integration: deepest core dependency for most of LLVM. Risks/study: huge API surface; start with `Module`, `Function`, `Instruction`, `LLVMContext`, and verifier/pass manager files.
