# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_R_AARCH64_ABS32.yaml

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_R_AARCH64_ABS32.yaml`
Purpose: success/failure test for `R_AARCH64_ABS32` range checking. The YAML builds a tiny relocatable ELF with one `R_AARCH64_ABS32` against symbol `x`; integration checks both correct low-32-bit application and correct out-of-range error text. Study note: useful ABI boundary test because it exercises diagnostic quality as well as relocation logic.
