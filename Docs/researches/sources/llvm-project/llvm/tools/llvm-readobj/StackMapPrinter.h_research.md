# Research: sources/llvm-project/llvm/tools/llvm-readobj/StackMapPrinter.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/StackMapPrinter.h`
- Purpose: header-only pretty-printer for LLVM stack map sections after parsing.
- Key symbols/config: template `prettyPrintStackMap` prints functions, constants, records, locations, and live-outs using the generic `StackMapParserT` API and `ScopedPrinter`.
- Integration, risks, study notes: used by the Mach-O dumper after choosing parser endianness. It is pure formatting code and assumes the parser already validated structure and bounds.
