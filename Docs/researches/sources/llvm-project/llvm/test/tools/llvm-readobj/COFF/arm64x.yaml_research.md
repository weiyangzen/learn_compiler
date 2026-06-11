# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x.yaml`
Minimal format-identification test for `IMAGE_FILE_MACHINE_ARM64X`. Like `arm64ec.yaml`, it only needs an empty `.text` section and section definition symbol to ensure `llvm-readobj` prints `COFF-ARM64X`. Low risk, high clarity.
