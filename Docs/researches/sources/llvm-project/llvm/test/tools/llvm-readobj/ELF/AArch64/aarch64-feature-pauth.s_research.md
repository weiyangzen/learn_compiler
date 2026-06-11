# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/aarch64-feature-pauth.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/aarch64-feature-pauth.s`
- Purpose/integration: multi-case `split-file` regression for AArch64 GNU property note decoding of `GNU_PROPERTY_AARCH64_FEATURE_PAUTH`; assembled with `llvm-mc` and checked through both `llvm-readelf --notes` and `llvm-readobj --notes`.
- Key/risk/study: each subfile hand-encodes `.note.gnu.property` records with property type `0xc0000001`, size `16`, platform/version payloads, plus corrupt short/long payload cases; important coverage is platform-name mapping (`invalid`, `baremetal`, `llvm_linux`, unknown), LLVM Linux bitfield expansion for versions `0x0/0x555/0xaaa/0xfff`, and explicit corruption reporting when `pr_datasz != 16`.
