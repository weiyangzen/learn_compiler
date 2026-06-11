# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Profile/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Profile/BUILD.gn`
Builds `LLVMBOLTProfile` for profile ingestion, aggregation, heatmaps, address translation, and YAML I/O. It depends on `Core`, `Passes`, `Utils`, and LLVM `Support`, so profile processing can reuse BOLT IR and pass logic. Risk is tight coupling between serialized profile formats and internal pass assumptions.
