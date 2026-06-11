# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-gcs.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-gcs.s`
Broad FEAT_GCS coverage: sysregs `GCSCR_*`, `GCSPR_*`, `GCSCRE0_EL1`; system instructions `gcsss1`, `gcsss2`, `gcspushm`, `gcspopm`; memory ops `gcsstr`, `gcssttr`; stack ops `gcspushx`, `gcspopcx`, `gcspopx`; and barrier alias `gcsb dsync`/`hint #19`. It checks feature gating, alias printing, and raw `sys/sysl/hint` fallback, so the main risk is inconsistent pretty-printing when the feature bit is absent.
