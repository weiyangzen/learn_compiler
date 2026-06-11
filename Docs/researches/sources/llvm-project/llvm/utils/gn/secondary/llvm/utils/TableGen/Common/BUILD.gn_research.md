# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/TableGen/Common/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/TableGen/Common/BUILD.gn`
Builds static library `LLVMTableGenCommon` with codegen-pattern/register/schedule/GlobalISel helpers, `GenVT`, `CodeGenTypes`, `Support`, and `TableGen`, plus `include_dirs = [".."]`. Role is shared heavy-lifting for `llvm-tblgen` and tests. Risk/study: many emitters depend on private shared utilities here.
