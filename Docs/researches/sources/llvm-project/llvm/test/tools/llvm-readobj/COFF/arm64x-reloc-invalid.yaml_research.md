# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x-reloc-invalid.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x-reloc-invalid.yaml`
Large multi-document negative-test suite for ARM64X dynamic relocation validation. Each document isolates one failure mode: bad RVA lookup, out-of-bounds section index, oversized directory offset, invalid directory size, truncated relocation payloads, bad block sizes/alignment, unexpected terminators, invalid relocation types/value sizes, unaligned RVAs/page RVAs, unsupported table version, and premature EOF. Integration role is defensive parsing coverage for `llvm-readobj` load-config/dynamic-relocation code; risk is chiefly maintenance burden due to many hand-authored malformed binaries.
