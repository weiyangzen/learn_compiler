# Research: sources/llvm-project/llvm/tools/llvm-readobj/ObjDumper.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/ObjDumper.h`
- Purpose: defines the common dumper interface and symbol-sorting abstraction for all `llvm-readobj` backends.
- Key symbols/config: `SymbolComparator` chains comparison predicates by priority; `ObjDumper` exposes a wide virtual surface with default no-op methods for format-specific features; warning dedup state lives in `Warnings` and `WarningHandler`; factory functions construct format-specific dumpers.
- Integration, risks, study notes: this is the central contract consumed by `llvm-readobj.cpp`. Many capabilities are optional and default to no-op, so actual CLI coverage depends entirely on subclass overrides.
