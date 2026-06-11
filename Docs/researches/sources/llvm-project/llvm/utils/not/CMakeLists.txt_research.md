# Research: sources/llvm-project/llvm/utils/not/CMakeLists.txt

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/not/CMakeLists.txt`
- Purpose: builds the `not` testing utility.
- Important symbols/config: `add_llvm_utility(not not.cpp)` and link against `LLVMSupport`.
- Dependencies: LLVM build macros.
- Integration role: provides the `not` helper widely used in lit `RUN:` lines.
- Risks: none visible in this build glue.
- Study notes: companion logic is entirely in `not.cpp`.
