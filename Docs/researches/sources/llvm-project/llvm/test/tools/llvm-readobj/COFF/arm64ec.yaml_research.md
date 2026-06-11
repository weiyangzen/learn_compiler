# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64ec.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64ec.yaml`
Minimal COFF header fixture asserting that `IMAGE_FILE_MACHINE_ARM64EC` is recognized and printed as `COFF-ARM64EC`. It contains only an empty `.text` section and a static section symbol. Study note: this is a pure format-identification smoke test.
