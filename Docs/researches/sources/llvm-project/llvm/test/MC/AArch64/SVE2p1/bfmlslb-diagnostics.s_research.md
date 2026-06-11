# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslb-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslb-diagnostics.s`
Negative test for `bfmlslb`, a widening BF16 multiply-subtract long bottom-half form. It checks lane index range `[0,7]`, rejects out-of-class lane source registers, and enforces result/source width pairing (`z*.s` destination with `.h` sources).

Integration role: parser validation for widening BF16 forms introduced with SVE2p1/SME2. Study note: unlike `bfmla/bfmls`, this file has no predicate or movprfx rules because the syntax is simpler.
