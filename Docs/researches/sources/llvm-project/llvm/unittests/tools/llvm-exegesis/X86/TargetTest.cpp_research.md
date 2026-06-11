# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/TargetTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/TargetTest.cpp`
- Exhaustive X86 `ExegesisTarget` contract suite: register reservation, `setRegTo` lowering for general/vector/mask/x87/flag/DF registers, memory-operand filling, back-to-back admissibility, and Linux syscall/mmap helper code generation.
- Important symbols: many matcher helpers (`IsMovImmediate`, `IsMovValueToStack`, `IsMovValueFromStack`, `IsStackAllocate`, `IsStackDeallocate`) plus target hooks like `fillMemoryOperands`, `allowAsBackToBack`, `generateMmap`, `generateLowerMunmap`, `moveArgumentRegisters`.
- Integration role: this is the strongest ABI/binary-tooling test in the subset because it asserts concrete MC instruction sequences chosen by exegesis for runtime setup. Major risk is brittleness to backend opcode-selection changes across feature sets (`+avx`, `+avx512*`).
