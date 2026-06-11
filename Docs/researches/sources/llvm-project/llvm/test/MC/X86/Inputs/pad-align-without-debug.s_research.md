# Research: sources/llvm-project/llvm/test/MC/X86/Inputs/pad-align-without-debug.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/Inputs/pad-align-without-debug.s`
- Purpose: non-debug twin of the `pad-align-with-debug` fixture for alignment regression testing.
- Important symbols/configuration: same `.text`, `.p2align`, `foo`, `L1`-`L7`, and branch structure, but no `.file` or `.loc`.
- Dependencies: assembler alignment/layout logic only.
- Integration role: baseline case for comparing padding/layout behavior without DWARF metadata in the stream.
- Risks: easy to let this drift from the debug version when editing, which would weaken A/B comparisons.
- Study notes: most useful when diffed against the debug variant; identical control flow means any result difference should come from debug directives, not code structure.
