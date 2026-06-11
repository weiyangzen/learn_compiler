# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcisync-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcisync-valid.s`
Positive encode/decode and alias test for `xqcisync`. It verifies ordinary and compressed encodings, with default aliasing of `qc.c.sync*` to their uncompressed mnemonic forms and `-M no-aliases` revealing the true compressed spellings. The final block proves small ordinary immediates compress automatically to the sparse-set encodings. Integration role is both encoding correctness and compression policy coverage. Risk: alias output for compressed sync hints is implementation-choice sensitive. Study note: compare this directly with the invalid file to see the allowed compressed immediate set.
