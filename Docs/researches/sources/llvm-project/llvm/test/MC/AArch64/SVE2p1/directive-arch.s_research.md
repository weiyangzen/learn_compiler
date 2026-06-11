# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch.s`
Positive test for `.arch` enabling of `sve2p1`, `sve-b16b16`, and `sve-aes2`. It assembles representative instructions and checks pretty-printed output.

Integration role: verifies directive-driven feature activation paths. Risk: it only tests success cases for a few mnemonics, so broader directive interactions live elsewhere.
