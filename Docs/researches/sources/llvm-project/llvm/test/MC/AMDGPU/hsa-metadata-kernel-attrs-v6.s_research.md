# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-attrs-v6.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-attrs-v6.s`
- Purpose: targeted metadata v6 test for the newer `.cluster_dims` kernel attribute.
- Important symbols/config: `--amdhsa-code-object-version=6`, `-mcpu=gfx1250`, `.cluster_dims: [4,2,1]`.
- Dependencies: metadata parser/printer with version-6 schema support.
- Integration role: proves v6 schema accepts and reprints cluster dimension data, a newer dispatch/topology attribute.
- Risks/study notes: intentionally narrow; good probe for schema-version branching.
