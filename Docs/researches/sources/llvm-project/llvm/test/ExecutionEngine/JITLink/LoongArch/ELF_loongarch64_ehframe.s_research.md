# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch64_ehframe.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch64_ehframe.s`
Purpose: debug-only `.eh_frame` splitting test for LoongArch64. `main` and `dup` both throw exceptions with `.cfi_*` annotations, and integration checks CIE/FDE discovery plus keep-alive edges in the debug trace. Risk: note the duplicated `.type main,@function` around `dup`; the test relies on emitted object behavior, not source elegance.
