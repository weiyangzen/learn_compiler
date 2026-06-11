# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/clip.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/clip.s`
Purpose: verifies narrowing clip instructions `vnclipu.*` and `vnclip.*` across vector, scalar, and immediate shift-count sources. Important symbols are the `.wv/.wx/.wi` forms and the maximum immediate `31`, which exercises immediate field boundaries. Integration role: validates encoding tables for narrowing fixed-point operations and their disassembly under both assembly and objdump paths. Risk/study note: narrowing operations often have overlap restrictions elsewhere, so this file is intentionally only the positive encoding matrix.
