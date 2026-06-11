# Research: sources/llvm-project/llvm/lib/XRay/Trace.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/Trace.cpp`
- Purpose: top-level XRay trace loader for naive binary, FDR binary, and YAML formats.
- Key symbols/config: `loadNaiveFormatLog`, `loadFDRLog`, `loadYAMLLog`, `loadTraceFile`, and `loadTrace`; FDR path chains producer -> indexer -> verifier -> expander.
- Dependencies/integration: depends on most XRay parsing helpers plus filesystem/memory mapping and YAML.
- Risks/study notes: format/version dispatch is explicit and conservative; FDR block sorting compares wallclock seconds and nanos with `&&`, which is a notable comparator detail to inspect closely.
