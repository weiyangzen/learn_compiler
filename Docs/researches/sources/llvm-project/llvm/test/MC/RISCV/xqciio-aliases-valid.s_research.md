# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciio-aliases-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciio-aliases-valid.s`
Alias-focused test for `xqciio` zero-offset syntax. It proves `qc.outw x5, (x10)` and `qc.inw x5, (x10)` parse and print as `0(base)` memory forms while preserving the same encodings. Integration role is assembler syntax sugar coverage. Risk: only the zero-offset alias is checked. Study note: this file complements the main valid/invalid tests by isolating parser shorthand behavior.
