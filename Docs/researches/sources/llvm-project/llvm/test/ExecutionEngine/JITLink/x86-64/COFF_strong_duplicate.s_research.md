# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_strong_duplicate.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_strong_duplicate.s`
Purpose: negative test for duplicate strong definitions. Two identical strong YAML objects define `func`, and `main` calls it; `llvm-jitlink` is expected to fail. Integration role: duplicate-definition detection for strong COFF symbols. Risk: no fine-grained `FileCheck`, just failure behavior.
