# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmops-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmops-diagnostics.s`
Negative companion for `bfmops`, structurally parallel to `bfmopa-diagnostics.s`. It validates the same restricted predicate syntax, tile legality, and BF16 element-width checks, but for the subtract form. Its role is mainly regression protection for diagnostic reuse across `bfmopa`/`bfmops`. Risk is duplicated logic: wording mismatches between sibling instructions would show up here first.
