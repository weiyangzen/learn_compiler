# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlxe-vsxe.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlxe-vsxe.s`
- Purpose: input corpus for RVV indexed load/store instructions, covering unordered (`vluxei*`, `vsuxei*`) and ordered (`vloxei*`, `vsoxei*`) forms.
- Important configuration: every instruction is preceded by `vsetvli zero, zero, e{8,16,32,64}, m{f8..m8}, ta, ma`, so the file sweeps EEW and LMUL combinations explicitly. All operations use base `(a0)`, destination/source `v8`, and index vector `v0`.
- Dependencies: requires RVV assembler support and whatever llvm-mca test imports this file to enable vector parsing; no standalone `RUN:` line exists here.
- Integration role: this is an `Inputs/` fixture, likely reused by higher-level RISCV llvm-mca tests to stress parsing/scheduling tables across many legal vector indexed memory variants.
- Risks: it validates breadth more than semantics; there are no embedded `CHECK:` expectations, and no masked forms or alternative registers, so coverage gaps would need to be caught by the consumer test.
- Study notes: the legal LMUL set narrows as EEW grows, which is useful for understanding RVV operand-encoding constraints reflected by the test matrix.
