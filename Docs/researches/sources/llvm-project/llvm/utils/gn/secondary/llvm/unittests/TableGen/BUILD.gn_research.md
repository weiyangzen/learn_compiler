# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/TableGen/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/TableGen/BUILD.gn`
Generates automata/searchable-table outputs from `Automata.td`, then builds `TableGenTests` with `Support`, `TableGen`, and `TableGen/Common`, adding `include_dirs = ["//llvm/utils/TableGen"]`. Role is testing tblgen-side helper logic and generated artifacts together. Risk/study: generated `.inc` files are first-class inputs here.
