# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-args-v3.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-args-v3.s`
- Purpose: round-trip test for v3 HSA metadata kernel argument YAML.
- Important symbols/config: `.amdgpu_metadata` block defines `.args` entries with `.offset`, `.size`, `.type_name`, `.value_kind`, `.value_type`, and `.address_space`.
- Dependencies: metadata YAML parser/printer only; no kernel descriptor emission in this file.
- Integration role: validates serialization order and spelling for argument records including hidden runtime args and printf buffer.
- Risks/study notes: purely textual format stability; useful reference for accepted value kinds in v3 metadata.
