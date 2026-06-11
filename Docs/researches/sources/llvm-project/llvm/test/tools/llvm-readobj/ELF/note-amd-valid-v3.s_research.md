# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amd-valid-v3.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amd-valid-v3.s`
- Purpose/integration: positive AMDGPU code object v3 note decoding test for embedded metadata YAML in `.note`.
- Key/risk/study: the important directive is `.amdgpu_metadata ... .end_amdgpu_metadata`, producing `NT_AMDGPU_METADATA`; this validates multiline metadata pretty-printing and preserves kernel fields like `.sgpr_count`, `.vgpr_count`, and `.wavefront_size`.
