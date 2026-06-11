# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/mv.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/mv.s`
Purpose: tests vector move/extract/insert operations and whole-register register-copy forms `vmv{1,2,4,8}r.v`. Important symbols include scalar/vector bridging ops `vmv.x.s` and `vmv.s.x`, plus grouped register moves that have strict alignment/valid-register constraints checked negatively elsewhere. Integration role: ensures MC encoding of value movement and grouped register transfer instructions, which matter for ABI shuffles and low-level codegen. Study note: the `vmv*r.v` family encodes register-group size directly and is not just syntactic sugar.
