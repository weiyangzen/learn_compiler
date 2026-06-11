# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-satshift-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-satshift-encoding.s`
Large Thumb-2 test for saturating shifts and narrowing rounds: register-controlled `vqshl`/`vqrshl`, immediate `vqshl`/`vqshlu`, and narrowing `vqshrn`/`vqshrun`/`vqrshrn`/`vqrshrun`. It spans signed/unsigned types, `d`/`q` widths, max legal immediates, and result narrowing from `q` to `d`. This is a dense encoder test where immediate interpretation and signedness are the key study risks.
