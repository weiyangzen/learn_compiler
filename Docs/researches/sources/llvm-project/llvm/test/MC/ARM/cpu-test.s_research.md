# Research: sources/llvm-project/llvm/test/MC/ARM/cpu-test.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cpu-test.s`
- Purpose: tests `.cpu` directive state changes affecting accepted instructions and pretty-printed CPU name.
- Important symbols/config: switches from `.cpu cortex-a8` to `.cpu arm9` to invalid `.cpu foobar` to `.cpu cortex-m3`; checks `dsb` accepted only under a CPU with barrier support and `sub sp,#16` after Cortex-M3 selection.
- Dependencies/integration: exercises target-feature recomputation during assembly, not just initial triple parsing.
- Risks/study notes: useful compact repro for “instruction legality changed after `.cpu` directive” bugs; also confirms unknown CPU diagnostics do not abort later directive parsing immediately.
