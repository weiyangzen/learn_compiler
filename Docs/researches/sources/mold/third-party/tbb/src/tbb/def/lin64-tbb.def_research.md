# Research: sources/mold/third-party/tbb/src/tbb/def/lin64-tbb.def

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/def/lin64-tbb.def`
- Purpose: Linux 64-bit export map for the TBB runtime.
- Important contents: same functional export surface as the 32-bit map, but mangled names reflect 64-bit `size_t`/`unsigned long`-based signatures.
- ABI detail: size-related exports use `m`/`l` forms instead of 32-bit `j`/`i`, e.g. allocator, bounded queue, arena phase, and address-wait APIs.
- Integration role: keeps the runtime ABI stable and platform-correct for 64-bit ELF linkers/loaders.
- Risks: any signature drift in source without a matching update here causes unresolved symbols or accidental ABI breaks.
