# Research: sources/llvm-project/llvm/test/MC/X86/CLWB-64.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CLWB-64.s`
- Purpose: 64-bit `clwb` encoding test.
- Important symbols/config: Uses standard x86-64 memory forms with no register-only cases.
- Dependencies: x86-64 MC address encoding and `clwb` instruction definition.
- Integration role: Confirms 64-bit emission of `clwb` bytes and signed disp8 handling.
- Risks: Narrow register/address coverage; no RIP-relative case.
- Study notes: Another minimal address-matrix test, useful when isolating ModRM/SIB bugs.
