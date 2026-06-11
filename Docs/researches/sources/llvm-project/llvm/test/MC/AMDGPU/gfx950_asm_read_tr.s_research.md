# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_read_tr.s

Source group: `group-006886-4f3cd11fd65a`
Grouped report: `Docs/researches/groups/group-006886-4f3cd11fd65a_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_read_tr.s`
- Purpose: focused positive test for gfx950 transformed DS read instructions and their exact encodings.
- Important configuration: `-show-encoding` on gfx950 plus negative rejection on gfx942.
- Important symbols: `ds_read_b64_tr_b4`, `ds_read_b64_tr_b8`, `ds_read_b64_tr_b16`, and `ds_read_b96_tr_b6`, each exercised with base and `offset:64` forms and with different destination register tuples.
- Dependencies: DS instruction encoder, register tuple validation, and subtarget gating that disables these instructions on gfx942.
- Integration role: isolates transformed-read support from the much larger gfx950 feature file, making DS read regressions easier to localize.
- Risks: coverage is narrow on purpose; it proves a few canonical encodings, not the full operand/error space. Companion negative coverage lives elsewhere.
- Study notes: compare this file with `gfx950-unsupported.s`: there, malformed operands and wave32 gating are tested; here, valid tuple shapes and encodings are locked down.
