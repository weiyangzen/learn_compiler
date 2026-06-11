# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-hdr-full-contents.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-hdr-full-contents.yaml`
Purpose: verifies explicit control of all auxiliary-header fields and that explicit values override any section-derived defaults, for both XCOFF32 and XCOFF64. Study note: `FlagAndTDataAlignment` and `Flag` interact differently between 32- and 64-bit layouts, which this test fixes in output expectations.
