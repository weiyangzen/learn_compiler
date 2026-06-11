# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO-check-dwarf-filename.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO-check-dwarf-filename.s`
Purpose: debugger-support test that DWARF line tables yield a source filename. The object includes dense DWARF v5-style `__debug_*` content plus line-table entries for `check-dwarf-filename.c`; debug logs must say that filename was chosen. Integration role: source metadata extraction for debug registration. Risk: large DWARF blob is handcrafted and format-sensitive.
