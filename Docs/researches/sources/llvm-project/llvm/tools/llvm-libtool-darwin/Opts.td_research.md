# Research: sources/llvm-project/llvm/tools/llvm-libtool-darwin/Opts.td

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-libtool-darwin/Opts.td`
Purpose: TableGen source for `llvm-libtool-darwin` CLI options. Important configuration symbols are helper classes `F/FF/S/SS/JS` and option defs like `deterministicOption`, `outputFile`, `fileList`, `archType`, `libraries`, `librarySearchDirs`, and `dependencyInfoPath`; it depends on LLVM `OptParser.td`. Integration role: defines the parser tables consumed by the C++ driver via generated `Opts.inc`; study note is that several options intentionally mirror Apple `libtool` syntax, including joined `-l`/`-L` handling and a hidden `-syslibroot` placeholder.
