# Research: sources/llvm-project/llvm/test/MC/PowerPC/fixup-out-of-range.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/fixup-out-of-range.s`
Negative fixup-range test for 14-bit and 24-bit branch relocations, both relative and absolute spellings. It checks out-of-range high/low cases and misalignment diagnostics; this is important because branch fixup validation sits between parser and object emission and can silently mis-encode if wrong.
