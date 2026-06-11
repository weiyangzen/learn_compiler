# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/unwind-arm64-image.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/unwind-arm64-image.yaml`
Full ARM64 PE image fixture with `.text`, `.rdata`/`.xdata`, and `.pdata`, used to test image-mode unwind parsing rather than object-mode parsing. Important symbols are `entry`, `_ZN4RAIID2Ev`, `__gxx_personality_seh0`, and the exception handler parameter `0x801FFFF`; the checked output covers function address resolution, epilogue scopes, and attached handler data. Risk is moderate because image RVAs, symbol table entries, and unwind blobs must stay aligned.
