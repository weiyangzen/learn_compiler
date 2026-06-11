# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-lsui.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-lsui.s`
Very broad FEAT_LSUI regression spanning unprivileged exclusive loads/stores (`ldtxr`, `ldatxr`, `sttxr`, `stltxr`), unprivileged pair loads/stores (`ldtp`, `sttp`, `ldtnp`, `sttnp`), transactional CAS/CASP variants (`cast`, `caspt`, etc.), and `swpt`/`ldt*`/`stt*` atomic families. It depends heavily on canonical address printing and feature gating; study note is that some mnemonics intentionally print as store-only aliases (`sttadd`, `sttclr`, `sttset`) when the return register is `xzr/wzr`.
