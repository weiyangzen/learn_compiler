# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/gpr-bypass.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/gpr-bypass.s`
- Purpose: broad scalar bypass/scheduling regression on `sifive-u74`, including base integer ops, branches, loads, and `Zba`/`Zbb`.
- Important configuration: `RUN:` enables `-mattr=+zba,+zbb`; the block contains 91 instructions and checks 109 cycles, 45.5 block throughput, plus full per-instruction latency/resource tables. Notable canonicalization appears in checks: `sltiu a0, a0, 1` is reported as `seqz a0, a0`.
- Dependencies: SiFive7 machine model, `Zba`/`Zbb` instruction support, FileCheck.
- Integration role: acts as a large integration test for scalar scheduling-table completeness and operand bypass consistency across many opcode classes, including load-to-use style sequences.
- Risks: because everything is asserted in one monolithic test, benign formatting or scheduling-table changes can create a large update surface; it is also harder to localize failures quickly.
- Study notes: the alternating `PipeA`/`PipeB` usage and inserted dependent instructions after `mul`, `cpop`, and loads make this a useful map of modeled bypass latency expectations.
