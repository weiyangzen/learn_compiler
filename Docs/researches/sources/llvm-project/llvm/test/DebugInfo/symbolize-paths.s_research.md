# Research: sources/llvm-project/llvm/test/DebugInfo/symbolize-paths.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-paths.s`
Purpose: path-composition regression test for absolute vs relative include directories in line tables. The important behavior is that `/absolute/1.cc` stays absolute, while `relative/2.cc` is prefixed with CU `DW_AT_comp_dir` `/comp_dir`; it runs under DWARF v4 and v5. Study note: this isolates path canonicalization logic from function-name lookup by forcing `--functions=none`.
