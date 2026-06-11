# Research: sources/llvm-project/llvm/utils/split-file/split-file.cpp

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/split-file/split-file.cpp`
- Purpose: splits one input file into multiple output files using separators like `--- part` or `//--- part`, optionally preserving original line numbers via leading blank lines.
- Key symbols/config: CLI options `input`, `output`, `leading-lines`, and `no-leading-lines`; `Part` stores byte spans plus `leadingLines`; `handle()` scans with `line_iterator`, validates part names, then writes each part using `ToolOutputFile`.
- Dependencies / risks / study notes: built on LLVM Support APIs (`MemoryBuffer`, `CommandLine`, `FileSystem`, `ToolOutputFile`, `WithColor`); `DenseMap` iteration makes output creation order unspecified; `noLeadingLines` is declared but unused in visible logic; output path deletion is fairly aggressive to ensure a directory can be created.
