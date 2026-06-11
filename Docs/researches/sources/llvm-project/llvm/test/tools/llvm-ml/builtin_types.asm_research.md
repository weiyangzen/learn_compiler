# Research: sources/llvm-project/llvm/test/tools/llvm-ml/builtin_types.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/builtin_types.asm`
Purpose: broad type-lowering test for MASM built-in scalar types and float encodings. Important symbols/configuration: aliases like `BYTE/DB`, signed variants, `FWORD/DF`, `QWORD/DQ`, `REAL4/8/10`, and equivalent decimal vs hex-float forms. Dependencies/integration: validates constant packing into GAS `.byte/.short/.long/.quad/.ascii`. Risks/study notes: `REAL10` checks raw byte emission, so endian/layout details are part of the contract.
