# Research: sources/llvm-project/llvm/tools/llvm-gsymutil/Opts.td

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-gsymutil/Opts.td`
- Purpose: TableGen definition of the `llvm-gsymutil` CLI.
- Important configuration: defines help/version/verbose flags and option families for `--convert`, `--symtab-file`, `--arch`, `--out-file`, `--verify`, `--num-threads`, `--segment-size`, `--address`, `--addresses-from-stdin`, merged-function controls, callsite import, JSON summary output, and hidden `--benchmark-reader`.
- Dependencies: LLVM option TableGen schema via `OptParser.td`.
- Integration role: generates the typed option IDs/string tables used by `llvm-gsymutil.cpp`.
- Study notes: several options are multi-use (`--arch`, `--merged-functions-filter`), and the help strings document important mode constraints that the C++ code enforces.
