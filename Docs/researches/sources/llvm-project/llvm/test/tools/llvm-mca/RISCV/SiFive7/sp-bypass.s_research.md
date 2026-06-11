# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/sp-bypass.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/sp-bypass.s`
- Purpose: targeted regression for stack-pointer operand bypass handling on `sifive-u74`.
- Important configuration: `RUN:` uses `-timeline -iterations=1`; source mixes compressed and uncompressed SP-producing/consuming instructions. Checks show canonicalized forms (`c.mv` -> `mv`, `c.addi4spn`/`c.addi16sp` -> `addi`) with 3-cycle latency and 2.5 block throughput.
- Dependencies: compressed instruction decoding, SiFive7 scheduling model, FileCheck.
- Integration role: isolates SP-specific bypass logic, which is easy to mishandle because `sp` is both an ABI-special register and a common base/update operand.
- Risks: only a short straight-line dependency chain is tested; no memory ops or branch consumers of `sp` appear.
- Study notes: the zero average wait times and compact timeline make this a clean reference for expected SP dependency propagation through canonicalized compressed instructions.
