# Research: sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/unique-retval-same-vtable.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/unique-retval-same-vtable.yaml`
Purpose: WPD fixture for multiple slots on the same vtable yielding the same unique return value. Important schema: type ID `_ZTS1C` has offsets `16` and `24`, both `Indir` with empty-string `ResByArg` key and `UniqueRetVal Info: 1`. Integration: covers deduplication/coexistence of same-result entries across offsets. Risks/study notes: the empty-string argument key is meaningful and easy to miss.
