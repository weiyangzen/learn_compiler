# Research: sources/llvm-project/llvm/test/MC/MachO/zerofill-text.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/zerofill-text.s`
Purpose: negative test that `.zerofill` cannot target non-zerofill section kinds like `__TEXT,__const`. Important symbols/configuration: exact diagnostic suggests using `.zero` or `.space` instead. Integration role: enforces directive restrictions and clearer user guidance; risk is accepting invalid Mach-O section/type combinations.
