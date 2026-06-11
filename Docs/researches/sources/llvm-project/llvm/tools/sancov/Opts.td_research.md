# Research: sources/llvm-project/llvm/tools/sancov/Opts.td

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/sancov/Opts.td`
Purpose: declarative option schema for `sancov`.  
Important symbols/config: helper classes `F`, `B`, `Eq`; option groups `generic_grp`, `action_grp`; action flags (`print`, `diff`, `union`, `symbolize`, `merge`, etc.), boolean toggles with `no_` forms, joined/separate string options like `strip_path_prefix`, `ignorelist`, `output`.  
Integration/risk/study notes: the file defines public CLI spelling and aliases, including compatibility aliases; typo `"Genric Options"` is visible but harmless unless surfaced directly in help text.
