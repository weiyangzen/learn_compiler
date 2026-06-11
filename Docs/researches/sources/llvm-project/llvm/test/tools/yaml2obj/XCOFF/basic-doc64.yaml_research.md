# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/basic-doc64.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/basic-doc64.yaml`
Purpose: XCOFF64 analogue of `basic-doc.yaml`, highlighting 64-bit layout differences such as string-table use for symbol names, different raw-data offsets, and no implicit aux entry on the `.text` `C_HIDEXT` symbol in the checked output. Study note: compare directly against the 32-bit file to see which defaults are format-dependent.
