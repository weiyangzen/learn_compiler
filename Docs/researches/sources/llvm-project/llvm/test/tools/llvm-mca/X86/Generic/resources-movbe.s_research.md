# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-movbe.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-movbe.s`
Purpose: checks byte-swap move `movbe` in 16/32/64-bit store and load forms. Important modeled behavior is asymmetry: store forms are `1 uOp / 1 cyc / 1.00 RT / MayStore`, while load forms are `2 uOps / 6 cyc / 0.50 RT / MayLoad`; stores use SBPort4 plus load/store ports, loads use SBPort0/1/5 plus load ports. Integration role: distinguishes `movbe` from plain moves by locking in endian-swap scheduling and exact canonical mnemonics (`movbew`, `movbel`, `movbeq`). Study note: this is a compact example of instruction-table testing where load and store directions are materially different.
