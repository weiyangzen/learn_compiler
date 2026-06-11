# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilb-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilb-valid.s`
Positive encode/decode and compression-pattern test for `xqcilb`. It covers extreme offsets, proves `qc.e.j*` can compress or relax to standard `c.j`, `c.jal`, `jal`, or `j` aliases when the target fits, and distinguishes `-M no-aliases` from default alias output. Integration role is both custom encoding validation and canonicalization behavior. Risk: offset-dependent aliasing is layout-sensitive. Study note: this file shows the extension acting as a superset form whose printed mnemonic depends on whether the target fits smaller standard encodings.
