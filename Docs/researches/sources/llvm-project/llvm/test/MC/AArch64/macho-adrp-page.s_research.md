# Research: sources/llvm-project/llvm/test/MC/AArch64/macho-adrp-page.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/macho-adrp-page.s`
Purpose: positive Mach-O `@page` relocation smoke test. Key behavior is emission of `ARM64_RELOC_PAGE21` for `adrp x3, Lbar@page`; integration is Mach-O relocation selection for PC-relative pages.
