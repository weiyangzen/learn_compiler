# Research: sources/llvm-project/llvm/test/MC/ARM/arm-it-block.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-it-block.s`
- Purpose/config: ARM-mode unified-syntax test where `it eq` is parsed but not emitted, leaving only `moveq`.
- Key coverage/integration/risk: protects mode-specific treatment of IT syntax and avoids erroneously encoding Thumb-only IT in ARM state.
