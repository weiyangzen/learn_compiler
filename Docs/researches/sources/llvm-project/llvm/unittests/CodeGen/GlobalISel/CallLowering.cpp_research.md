# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CallLowering.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CallLowering.cpp`
- Purpose: focused unit test for `CallLowering::setArgFlags` handling of `byref` pointer arguments.
- Key symbols: `TargetCallLoweringTest` subclasses `CallLowering` only to reach the helper; it parses a small IR function `foo(ptr, ptr byref(i32) align(4))`, builds `ArgInfo` for each argument, then checks `isPointer()`, `isByRef()`, and `getByRefSize()`.
- Dependencies/integration/risks: this is purely IR-attribute-to-lowering-flags coverage, not target lowering; because it uses dummy vregs and a null target hook in the base class, it isolates ABI flag derivation from register assignment details.
