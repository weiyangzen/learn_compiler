# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-attrs-v3.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-attrs-v3.s`
- Purpose: round-trip test for non-argument kernel attributes in v3 metadata.
- Important symbols/config: `.reqd_workgroup_size`, `.workgroup_size_hint`, `.vec_type_hint`, plus common kernel properties.
- Dependencies: metadata parser/printer for array-valued and scalar kernel attributes.
- Integration role: guards YAML formatting and preservation of workgroup and vectorization hints.
- Risks/study notes: textual normalization matters; check lines intentionally tolerate reordered spacing but expect structured output.
