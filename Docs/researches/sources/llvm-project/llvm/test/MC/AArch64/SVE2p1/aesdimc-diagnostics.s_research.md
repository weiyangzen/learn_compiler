# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesdimc-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesdimc-diagnostics.s`
Negative diagnostic coverage for `aesdimc`, structurally identical to `aesd-diagnostics.s`. It checks vector-list size/alignment/type, `q` lane width, lane range, and destination/source list matching.

Study note: this and the other AES diagnostics files are mostly parser-contract tests around sophisticated operand shapes rather than arithmetic semantics. Integration role: prevent regressions in the operand matcher for AES inverse mix-columns forms.
