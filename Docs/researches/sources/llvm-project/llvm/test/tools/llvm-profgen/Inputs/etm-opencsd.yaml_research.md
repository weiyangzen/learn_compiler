# Research: sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/etm-opencsd.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/etm-opencsd.yaml`
ELF YAML fixture carrying two executable sections and large raw instruction byte streams extracted from OpenCSD sample traces. Important symbols are ARM `foo` and `bar`, section addresses, and `.ARM.attributes`; the comments explicitly tie it to ETM trace decoding verification. It integrates with `llvm-profgen` ETM decoding tests; risk is that the binary blobs are opaque and must stay aligned with whatever trace expectations the tests assert.
