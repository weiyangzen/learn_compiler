# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/no-vsetvli-to-start.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/no-vsetvli-to-start.s`
- Purpose: checks X280 default behavior before any `vsetvli`.
- Important symbols/config: first `vadd.vv` is worst-case `16.00`; after `vsetvli e8,m1`, second `vadd.vv` becomes `2.00`.
- Dependencies/integration: pure `vsetvli`-driven modeling without comment instruments.
- Risks/study notes: complements the instrumentation tests by proving normal architectural state tracking still works when explicit comments are absent.
