# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/TestBase.h

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/TestBase.h`
- Provides `X86TestBase` with configurable CPU/features, default triple `x86_64-unknown-linux`, and one-time X86 target/asm/exegesis initialization.
- Important because many tests rely on real assembly parsing/printing, not just MC target state.
- Integration role: common fixture for almost every X86 exegesis test.
