# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x-reloc.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x-reloc.yaml`
Positive ARM64X dynamic relocation suite plus hybrid-object hex-dump/export behavior. Document 1 and 2 validate version 1 and version 2 relocation table formats, CHPE metadata printing, decoded `VALUE`/`ZERO`/`DELTA` entries, and ARM64X-to-ARM64EC hybrid hex remapping; document 3 checks export RVA rewriting in the hybrid view. This file is central for ARM64X relocation semantics, and the risk is very high coupling between relocation encodings, transformed hex dumps, and dual-architecture reporting.
