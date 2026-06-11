# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-long.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-long.s`
- Purpose/integration: negative YAML fixture for malformed AArch64 extended build attributes, generated with `yaml2obj` and expected to fail in `llvm-readobj --arch-specific`.
- Key/risk/study: the encoded subsection size is intentionally larger than the actual bytes, so the tool must diagnose `invalid Extended Build Attributes subsection size`; the important detail is that offset reporting is part of the contract.
