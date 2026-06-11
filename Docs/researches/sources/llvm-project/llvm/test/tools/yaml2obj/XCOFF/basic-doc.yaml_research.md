# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/basic-doc.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/basic-doc.yaml`
Purpose: baseline XCOFF32 document showing default filling of omitted header/section/symbol fields, relocation defaults, duplicate section names, multi-flag sections, and implicit auxiliary entry creation for `C_HIDEXT`. Integration is `llvm-readobj --headers --symbols`; study note: this is a good compact map of yaml2obj’s defaulting policy for XCOFF32.
