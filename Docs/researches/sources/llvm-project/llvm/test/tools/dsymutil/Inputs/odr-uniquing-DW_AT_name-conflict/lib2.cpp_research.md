# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib2.cpp

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/odr-uniquing-DW_AT_name-conflict/lib2.cpp`
Purpose: second TU for the ODR-uniquing/name-conflict fixture. Important content: same weak `lib1_internal()` body as `lib1.cpp`. Integration: creates duplicate weak definitions with similar debug info for dsymutil to merge/uniquify. Risks/study notes: intentional duplication is the test.
