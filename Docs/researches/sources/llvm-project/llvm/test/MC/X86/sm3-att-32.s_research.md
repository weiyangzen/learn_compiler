# Research: sources/llvm-project/llvm/test/MC/X86/sm3-att-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm3-att-32.s`
Purpose: AT&T 32-bit coverage for SM3 instructions `vsm3msg1`, `vsm3msg2`, and `vsm3rnds2` across register and varied memory operands. Important values: large displacements and immediate `$123` on `vsm3rnds2`. Integration role: validates ternary-vector-plus-memory encoding on i686; risk is wrong immediate placement or VEX form selection.
