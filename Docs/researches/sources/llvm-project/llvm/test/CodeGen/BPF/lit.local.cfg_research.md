# Research: sources/llvm-project/llvm/test/CodeGen/BPF/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/BPF/lit.local.cfg`
- Purpose: enables BPF codegen tests only on supported builds and excludes AIX.
- Key symbols/config: `"BPF"` target check and `"system-aix"` feature exclusion.
- Dependencies/integration: lit local config.
- Risks/study notes: extra platform exclusion here matters because many other `lit.local.cfg` files only gate on target presence.
