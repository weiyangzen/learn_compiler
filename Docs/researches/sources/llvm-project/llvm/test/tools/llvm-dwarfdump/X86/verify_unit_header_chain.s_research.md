# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_unit_header_chain.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_unit_header_chain.s`
Purpose: focused negative test for `.debug_info` unit-header chain validation. It hand-builds several consecutive units with invalid unit type, unsupported address size, bad version, invalid abbrev offset, and oversized length; integration is the first-pass header walker before full DIE verification, and the risk is recovering far enough after one bad unit to diagnose later ones accurately.
