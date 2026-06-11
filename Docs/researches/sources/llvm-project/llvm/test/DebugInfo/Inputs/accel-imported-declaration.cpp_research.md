# Research: sources/llvm-project/llvm/test/DebugInfo/Inputs/accel-imported-declaration.cpp

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/accel-imported-declaration.cpp`
Small C++ source used to produce debug-info fixtures around namespace aliases, `using namespace`, and imported declarations. Important symbols are `A::B::C::a`, alias `A::C`, and `using B::C::a`; its integration role is as a build recipe input, not a runtime test.
