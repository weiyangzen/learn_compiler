# Research: sources/llvm-project/llvm/test/MC/AMDGPU/amdgpu-info-roundtrip.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/amdgpu-info-roundtrip.s`
Purpose: round-trip and object-emission test for `.amdgpu_info` metadata blocks and their TLV/string-table encoding.
Important symbols/configuration: functions `my_kernel`, `helper`, `addr_taken_func`, external `extern_func`; directives for flags, SGPR/VGPR/AGPR counts, private segment size, resource-use edge, call edge, indirect call, and type ID `"vi"`.
Dependencies/integration: validates `.amdgpu.info` and `.amdgpu.strtab` sections, string deduplication, and relocations to function/resource symbols.
Risks/study notes: important ABI-facing test for metadata serialization format, not just text round-trip.
