# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-condbr-without-dots.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-condbr-without-dots.s`
- Purpose: confirms parser acceptance of undotted conditional branch mnemonics and canonical printing with dotted forms.
- Important symbols/configuration: tests `beq/bne/.../bal` against label `lbl`; output is normalized to `b.eq`, `b.ne`, etc.
- Dependencies/integration role: purely parser/printer alias normalization for conditional branches.
- Risks: no encoding assertions, only textual normalization.
- Study notes: useful when tracing legacy/ARM-style mnemonic acceptance in the AArch64 parser.
