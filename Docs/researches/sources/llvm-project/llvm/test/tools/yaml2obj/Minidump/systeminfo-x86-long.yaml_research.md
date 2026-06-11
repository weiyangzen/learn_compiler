# Research: sources/llvm-project/llvm/test/tools/yaml2obj/Minidump/systeminfo-x86-long.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/Minidump/systeminfo-x86-long.yaml`
Purpose: negative test for oversized x86 `Vendor ID`; the rest of the x86 CPU fields are present to keep the record otherwise well-formed. Study note: `Vendor ID` is validated as fixed-width text, not hex.
