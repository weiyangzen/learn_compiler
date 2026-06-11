# Research: sources/llvm-project/llvm/tools/llvm-objcopy/InstallNameToolOpts.td

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/InstallNameToolOpts.td`
Defines Mach-O `install_name_tool`-style options: `add_rpath`, `prepend_rpath`, `delete_rpath`, `delete_all_rpaths`, `rpath old new`, `id`, and `change old new`. It integrates through `InstallNameToolOpts.inc` into a dedicated opt table/parser path, separate from generic objcopy/strip flags. Study note: names and arities here directly shape later conflict checking in `parseInstallNameToolOptions`, especially for duplicate or contradictory rpath edits.
