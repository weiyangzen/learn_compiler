# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/zero-reg.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/zero-reg.s`
- Purpose: checks llvm-mca behavior when `zero`/`x0` is used both as a source and as a destination on Andes NX45, especially that x0 does not create false dataflow effects.
- Important configuration: `# RUN` enables `-timeline -iterations=1`; the sequence mixes `sb zero`, a real load/store dependency through `a2`, and `add zero, a3, a4` beside a normal `add a5, a3, a4`.
- Dependencies and integration: relies on Andes45 ALU/LSU model and timeline rendering; FileCheck asserts total cycles, resource pressure, and per-instruction timeline slots.
- Risks and study notes: the test only samples a tiny zero-register surface area, but it is useful because the timeline shows `add zero, ...` is still issued as an ALU op while not feeding later instructions; average wait times remaining zero make this mainly a dependency-model sanity test.
