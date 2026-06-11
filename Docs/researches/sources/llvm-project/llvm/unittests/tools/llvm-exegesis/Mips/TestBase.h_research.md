# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/TestBase.h

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/TestBase.h`
- Provides `MipsTestBase`, a common fixture that constructs `LLVMState` for `"mips-unknown-linux"` / `"mips32"` and registers the Mips exegesis target once.
- Important symbol is `const LLVMState State`, reused across Mips tests.
- Integration role: keeps target initialization consistent; any backend init ordering issue will fan out to all Mips tests.
