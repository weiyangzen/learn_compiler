# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-crypto.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-crypto.s`
- Purpose: encoding test for AArch64 crypto extension instructions: AES and SHA1/SHA256.
- Important symbols/configuration: dual `RUN` lines enable `crypto` and `+crypto,+fuse-aes`; `foo:` covers base and verbose syntax for `aese/aesd/aesmc/aesimc`, `sha1*`, `sha256*`.
- Dependencies/integration role: tests feature-gated instruction tables, operand-shape parsing (`q`, `s`, `v` forms), and canonical printing.
- Risks: limited to positive cases and a narrow subset of crypto ISA; does not cover diagnostics when features are absent.
- Study notes: helpful for seeing mixed scalar/vector operand conventions in SHA instructions, which are less obvious than AES forms.
