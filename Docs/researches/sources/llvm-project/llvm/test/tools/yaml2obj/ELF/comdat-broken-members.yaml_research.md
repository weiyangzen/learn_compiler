# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken-members.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken-members.yaml`
- Purpose: negative coverage for `SHT_GROUP.Members` resolution when member section names do not exist.
- Study note: the important behavior is multi-diagnostic reporting for each unknown member entry, not just one group-level failure.
