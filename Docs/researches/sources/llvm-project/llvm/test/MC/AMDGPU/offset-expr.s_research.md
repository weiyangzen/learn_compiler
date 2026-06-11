# Research: sources/llvm-project/llvm/test/MC/AMDGPU/offset-expr.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/offset-expr.s`
Purpose: checks that label-difference expressions in scalar literal operands resolve to correct 32-bit low/high parts. Important symbols/configuration: blocks `BB0`, `BB1`, `BB2` and expressions like `(BB2-BB1)&4294967295` and `(BB0-BB1)>>32` are matched against disassembly literals. Dependencies/integration: combines assembler expression folding, object emission, and `llvm-objdump` decoding. Risks/study notes: this is a compact regression for signed/unsigned label deltas; the backward jump case verifying `0xfffffff0`/`0xffffffff` is the key negative-offset check.
