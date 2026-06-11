# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/utils/TableGen/lldb_tablegen.gni

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/utils/TableGen/lldb_tablegen.gni`
Defines the `lldb_tablegen` template, a thin wrapper over generic `tablegen()` that swaps in `//lldb/utils/TableGen:lldb-tblgen`. Its role is build-DSL convenience and consistency for LLDB-generated `.inc` files; the commented-out include-path args are worth noting if generation ever needs additional TableGen include dirs.
