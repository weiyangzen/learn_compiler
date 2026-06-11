# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth-globals.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth-globals.s`
Purpose: runtime ptrauth verification for eight different global-pointer signing modes on arm64e. Important symbols are `_p1`..`_p8` and backing globals `_a`..`_h`; `_main` authenticates each pointer using IA/DA keys, address diversity, and fixed discriminators. Integration role: this is one of the few execution-required tests because correctness is validated by hardware authentication, not static bits alone.
