# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/OverloadedPtr.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/OverloadedPtr.td`
Purpose: checks that overloaded pointer types (`iPTR`, `llvm_anyptr_ty`) import into GlobalISel as pointer-class checks rather than fixed LLT equality. Important symbols are `ANYLOAD`, `int_mytarget_anyptr`, and `frag_anyptr`; risk is rejecting overloaded-pointer patterns or emitting `GIM_CheckType` where `GIM_CheckPointerToAny` is required.
