# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amdgpu-invalid.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amdgpu-invalid.s`
- Purpose/integration: malformed AMDGPU note handling test using YAML-built sections, verifying both “invalid metadata but still text-like” and raw-byte fallback cases.
- Key/risk/study: `.note.foo` contains `NT_AMDGPU_METADATA` missing `amdhsa.version`, so output must include `Invalid AMDGPU Metadata` plus the decoded body; `.note.bar` contains short binary descs that must dump as hex instead of pretending to be metadata.
