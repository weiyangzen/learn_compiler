# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-hdr-defaults.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-hdr-defaults.yaml`
Purpose: documents how XCOFF auxiliary header fields are auto-derived from the first section of each type (`STYP_TEXT`, `DATA`, `BSS`, `TDATA`, `TBSS`, `LOADER`) when omitted, across 32- and 64-bit formats. Integration is `llvm-readobj --auxiliary-header`; study note: the derivation is order-sensitive and architecture-specific, with 64-bit defaults adding flag bits like `0x80`/`0x8000`.
