# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/TableGen/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/TableGen/BUILD.gn`
Builds `llvm-min-tblgen` and full `llvm-tblgen`; the latter pulls in `Basic`, `Common`, `llvm-config`, `CodeGenTypes`, `Support`, and `TableGen`, with a large emitter source list and local include dir. Role is the central code-generation toolchain for LLVM-generated headers. Risk/study: emitter granularity is high, and build issues here ripple widely.
