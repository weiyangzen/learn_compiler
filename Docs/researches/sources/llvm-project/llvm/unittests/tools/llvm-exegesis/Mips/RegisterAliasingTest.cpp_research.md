# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/RegisterAliasingTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/RegisterAliasingTest.cpp`
- Tests `RegisterAliasingTracker` and cache behavior against Mips register aliases and register-class unions.
- Important symbols: `aliasedBits()`, `getOrigin()`, `RegisterAliasingTrackerCache`, and specific register-class IDs like `GPR64_with_sub_32_in_GPRMM16MoveP_and_GPRMM16ZeroRegClassID`.
- Integration role: validates alias analysis used by snippet generation. Risk is target-tablegen coupling: class IDs and alias sets are backend-generated facts.
