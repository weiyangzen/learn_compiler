# Research: sources/llvm-project/llvm/test/MC/ARM/aligned-blx.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/aligned-blx.s`
- Purpose/config: Mach-O mixed ARM/Thumb branch test focused on `blx` alignment behavior.
- Key coverage/integration/risk: defines Thumb `_f1`, aligned ARM `_aligned`, and aligned Thumb caller `_test` to probe `Align(PC,4)` effects on `blx`; this is a classic binary-accuracy edge case for interworking calls.
