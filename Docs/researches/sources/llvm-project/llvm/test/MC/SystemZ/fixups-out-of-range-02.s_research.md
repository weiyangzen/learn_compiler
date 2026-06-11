# Research: sources/llvm-project/llvm/test/MC/SystemZ/fixups-out-of-range-02.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-out-of-range-02.s`
- Purpose: checks PC-relative fixup range enforcement for halfword-scaled branch/immediate fields of several widths.
- Important symbols/configuration: `-mcpu=zEC12`; comments split cases into 12-bit, 24-bit, 16-bit, and note lack of >32-bit support; uses `.space` to place labels just beyond allowed ranges for `bprp` and `cij`.
- Dependencies: PC-relative fixup computation, halfword scaling, instruction-specific signed bounds, and exact code-size accounting.
- Integration role: protects correctness of branch/immediate validation where architecture encodes offsets in units of 2 bytes rather than raw bytes.
- Risks: sensitive to instruction size assumptions; the “32-bit unsupported” comment means there is an acknowledged validation gap not covered here.
- Study notes: the checked numeric bounds reveal the actual scaled representable intervals, e.g. `-4096..4094` rather than symmetric byte counts.
