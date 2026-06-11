# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-lrcpc3.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-lrcpc3.s`
Regression for FEAT_LRCPC3 load/store forms: `stilp`, `ldiapp`, pre/post-indexed `stlr`/`ldapr`, unprivileged `stlur`/`ldapur`, and SIMD `stl1`/`ldap1`. The file exercises syntactic aliases like omitted `#0`, signed offsets, and `sp` addressing under `+rcpc3`, with absence expected to print `<unknown>`; study note is that this is as much a parser-normalization test as an encoding test.
