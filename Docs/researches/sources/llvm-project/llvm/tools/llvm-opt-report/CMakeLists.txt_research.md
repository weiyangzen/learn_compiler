# Research: sources/llvm-project/llvm/tools/llvm-opt-report/CMakeLists.txt

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-opt-report/CMakeLists.txt`
- Build recipe for `llvm-opt-report`.
- Links only `Demangle`, `Remarks`, and `Support`, matching a report generator that consumes optimization remark files rather than IR/object files.
- Integration note: no codegen or object dependencies, so this tool is purely analysis/reporting-side.
