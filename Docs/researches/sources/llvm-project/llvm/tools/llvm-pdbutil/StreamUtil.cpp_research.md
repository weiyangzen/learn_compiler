# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/StreamUtil.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/StreamUtil.cpp`
Maps raw stream indices in a native `PDBFile` to semantic labels. `discoverStreamPurposes()` probes DBI/TPI/IPI/Info streams, records module and named-stream ownership, then fills a `SmallVector<StreamInfo>` by matching well-known special streams, hash streams, debug streams, module streams, and fallback `???` streams; missing-stream errors are explicitly consumed at the end. Dependencies are native PDB stream APIs and constants like `StreamPDB`/`DbgHeaderType`; study note: stream classification is entirely heuristic by index relationships, so conflicts or future stream kinds would need updates here.
