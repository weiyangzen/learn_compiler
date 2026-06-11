# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64.s`
Mixed negative suite for `mips4` with a 64-bit triple, rejecting later instructions such as `clo/clz`, `dclo/dclz`, `deret`, `madd/msub` families, `mul`, and indexed FP memory; it also checks pre-MIPS32 selector diagnostics. The comment says this should move once MIPS5 support is available, which exposes suite organization debt. Integration-wise it captures a broad version boundary, but the file mixes several historical feature layers.
