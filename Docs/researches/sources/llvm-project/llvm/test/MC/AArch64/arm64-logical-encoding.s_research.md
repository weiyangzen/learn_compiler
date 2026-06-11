# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-logical-encoding.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-logical-encoding.s`
- Purpose: encoding test for logical immediate and shifted-register instruction families, including alias-sensitive cases like `orr wzr/xzr`.
- Important symbols/configuration: `foo:` covers `and/ands/eor/orr` immediates and shifted register forms for `and/ands/bic/bics/eon/eor/orr/orn` with all shift kinds, plus masks near all-ones boundaries.
- Dependencies/integration role: checks logical-immediate decoder/encoder, shift field encoding, and immediate pretty-printing in hex/canonical mask form.
- Risks: immediate-encoding space is huge; this samples representative masks but not exhaustive patterns. Alias interactions with `mov` are intentionally not the focus here.
- Study notes: useful for seeing which masks LLVM accepts as logical immediates and for comparing `shifted register` opcode family deltas across base mnemonics.
