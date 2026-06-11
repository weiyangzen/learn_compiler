# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/PowerPC/TestBase.h

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/PowerPC/TestBase.h`
- Defines `PPCTestBase` with `LLVMState::Create("powerpc64le-unknown-linux", "ppc64le")` and one-time PowerPC/exegesis initialization.
- Serves the same role as the Mips/RISCV/X86 test bases.
- Risk is low; it mainly centralizes triple/CPU defaults used by all PPC unit tests.
