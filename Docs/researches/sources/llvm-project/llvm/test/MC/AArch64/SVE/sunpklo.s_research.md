# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpklo.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpklo.s`
Positive regression for `sunpklo` across the supported `b->h`, `h->s`, and `s->d` widening ladder, with exact encodings and unknown-decode checks. It complements `sunpkhi.s` and together these two files bracket unpack-low/high behavior.
