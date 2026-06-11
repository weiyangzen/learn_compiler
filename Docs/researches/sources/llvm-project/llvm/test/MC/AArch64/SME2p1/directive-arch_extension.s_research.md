# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch_extension.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch_extension.s`
Positive `.arch_extension` enablement coverage. It shows piecemeal extension activation is enough for `sqcvt`, `bfclamp`, `bfadd`, and `aesdimc`, and it also checks normalized pretty-printing for `bfadd`’s implicit `vgx2` form. Integration role is feature-control regression coverage at the directive layer, separate from `-mattr` command-line handling.
