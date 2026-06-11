# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/unwind-x86_64-image.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/unwind-x86_64-image.yaml`
x86_64 PE image counterpart for unwind parsing. It checks both version-2 and version-1 x64 unwind info, including epilog opcodes, `ALLOC_SMALL`, handler flags, and personality-function resolution. Integration role is image-mode x64 unwind coverage; study note: unlike the ARM64 case, unwind info lives in classic x64 `.xdata` format.
