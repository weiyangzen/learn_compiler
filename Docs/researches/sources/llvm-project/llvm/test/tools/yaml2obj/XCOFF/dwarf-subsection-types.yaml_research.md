# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/dwarf-subsection-types.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/dwarf-subsection-types.yaml`
Purpose: tests XCOFF DWARF section subtype encoding and round-tripping, plus validation that subtype low bits must be zero and only `STYP_DWARF` sections may carry `DWARFSectionSubtype`. Integration is `obj2yaml` for positive cases and `not yaml2obj` for negatives.
