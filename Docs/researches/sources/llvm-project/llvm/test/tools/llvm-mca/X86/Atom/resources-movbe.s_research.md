# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-movbe.s

Source group: `group-007086-589ef5f18ed2`
Grouped report: `Docs/researches/groups/group-007086-589ef5f18ed2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-movbe.s`
- Purpose: focused regression for `movbe` load/store forms at 16-, 32-, and 64-bit widths on Atom.
- Important symbols/data: all six forms are `1` uop, latency `1`, throughput `1.00`; stores set `MayStore`, loads set `MayLoad`.
- Integration role: validates that endianness-swapping moves are treated as simple single-uop operations in Atom’s instruction tables.
- Dependencies: plain `llvm-mca` + `FileCheck` on the `x86_64` Atom target.
- Study note/risk: intentionally narrow and easy to maintain, but it only covers memory/register directionality and width, not alignment or interaction with other byte-swap instructions.
