# Research: sources/llvm-project/llvm/utils/TableGen/X86ModRMFilters.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86ModRMFilters.cpp`
Purpose: provides out-of-line virtual anchors for the X86 ModR/M filter hierarchy. Important symbols/deps: `ModRMFilter::anchor()` and one anchor override per concrete filter class; it only depends on `X86ModRMFilters.h`. Integration/risk/study notes: this is a standard vtable/emission pattern with no logic; useful only insofar as it keeps polymorphic filter types linkable from one TU.
