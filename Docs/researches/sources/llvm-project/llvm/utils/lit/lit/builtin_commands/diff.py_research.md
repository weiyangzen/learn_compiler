# Research: sources/llvm-project/llvm/utils/lit/lit/builtin_commands/diff.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/builtin_commands/diff.py`
Portable `diff` replacement supporting unified/context text diff, binary diff, recursive directory comparison, whitespace-ignore modes, `-I`, `-r`, and `--strip-trailing-cr`. Important symbols are `DiffFlags`, `compareTwoFiles/TextFiles/BinaryFiles`, `getDirTree`, and `compareDirTrees`; it depends on `difflib`, `locale`, and helper `util.abs_path_preserve_drive`. Risk: option coverage is partial vs system `diff`, and recursive/tree comparison behavior is custom.
