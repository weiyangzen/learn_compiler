# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/B/B_linux.yaml

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/B/B_linux.yaml`
- Purpose: ELF shared-object fixture parallel to A, but exporting `sayB`.
- Important contents: same overall x86_64 `ET_DYN` structure as A; `.rodata` contains `"Hello from B\0"`, dynamic symbol table exports `sayB`, and PLT/GOT/RELA records again reference libc `puts` and weak runtime hooks.
- Dependencies: standard ELF shared-library metadata plus the same relocation and loader structures as A.
- Integration role: companion fixture for multi-dylib/linking tests that need distinct exported symbol names and payload strings while keeping layout nearly identical.
- Risks / study notes: because A and B are structurally similar, tests can isolate symbol-name and dependency-graph behavior without incidental binary-shape differences. That also means accidental fixture drift between A and B would be easy to miss but could affect deterministic comparisons.
