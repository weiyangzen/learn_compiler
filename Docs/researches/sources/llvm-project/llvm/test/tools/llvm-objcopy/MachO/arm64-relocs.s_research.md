# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/arm64-relocs.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/arm64-relocs.s`
- Purpose: Copy-roundtrip test proving Mach-O ARM64 relocations, specifically `ARM64_RELOC_ADDEND` and `ARM64_RELOC_BRANCH26`, survive `llvm-objcopy` unchanged. The source is just `_foo` calling `_bar + 123`.
- Dependencies/integration/risk/study notes: Depends on `aarch64-registered-target`, `llvm-mc`, `llvm-objcopy`, and `cmp`. The entire ABI point is in the encoded relocation pair behind `bl _bar + 123`; this is a narrow but critical relocation-preservation case.
