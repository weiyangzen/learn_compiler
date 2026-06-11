# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/suqadd-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/suqadd-diagnostics.s`
Purpose: diagnostics for predicated saturating signed-plus-unsigned add `suqadd`. It checks destination/source register aliasing, equal element sizes, correct `/m` predicate form, and restricted predicate range, which are common rules for many predicated arithmetic instructions in this directory.
