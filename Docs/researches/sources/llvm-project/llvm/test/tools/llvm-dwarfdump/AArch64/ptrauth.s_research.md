# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AArch64/ptrauth.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AArch64/ptrauth.s`
- Purpose/role: Tests dumping and verification of LLVM pointer-authentication DWARF extension types on arm64 Darwin.
- Key content: Four variables `p1`..`p4` reference `DW_TAG_LLVM_ptrauth_type` DIEs with combinations of key, address discrimination, extra discriminator, ISA-pointer flag, null-authentication flag, and authentication mode.
- Risks/study notes: High-value vendor-extension fixture for new DWARF tags/attributes. The printed human-readable type spellings are part of the contract.
