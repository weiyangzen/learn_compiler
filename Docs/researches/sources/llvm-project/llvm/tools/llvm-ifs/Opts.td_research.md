# Research: sources/llvm-project/llvm/tools/llvm-ifs/Opts.td

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-ifs/Opts.td`
- Purpose: TableGen definition of the `llvm-ifs` command line.
- Important configuration: options cover target/arch metadata, input/output formats and paths, symbol exclusion, IFS target hints/stripping, soname, stripping of undefined/needed/size fields, and `--write-if-changed`.
- Dependencies: LLVM `OptParser.td`.
- Integration role: generates the parser tables used by the tool driver.
- Study notes: several options are marked deprecated in help text (`--output`, `--output-format`), indicating compatibility baggage in the CLI surface.
