# Research: sources/llvm-project/llvm/test/MC/ARM/arm-load-store-multiple-deprecated.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-load-store-multiple-deprecated.s`
- Purpose/config: warning/error regression for deprecated or invalid register lists in ARM load/store-multiple and push/pop instructions, with `--fatal-warnings` and v6/v7/v8 target variation.
- Key coverage/integration/risk: checks deprecation of `pc` in store lists, simultaneous `lr`+`pc` in loads, v7+ rejection of `sp` in `pop`, and a set of valid counterexamples; strong diagnostic-compatibility coverage.
