# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/CMakeLists.txt`
- Central exegesis test aggregator: seeds common includes, link components, default sources, and helper functions to let target subdirectories append sources/libraries/components.
- Conditionally includes `X86`, `AArch64`, `PowerPC`, `Mips`, and `RISCV` test fragments based on `LLVM_TARGETS_TO_BUILD`, then emits `LLVMExegesisTests`.
- Integration role: shared build plumbing for all exegesis unit tests; study note: helpers mutate parent-scope variables, so ordering matters and duplicate link components are deduplicated late.
