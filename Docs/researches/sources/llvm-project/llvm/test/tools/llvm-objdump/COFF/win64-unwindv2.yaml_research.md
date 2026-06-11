# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/win64-unwindv2.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/win64-unwindv2.yaml`
- Purpose: COFF executable fixture for `--unwind-info`, specifically covering Windows x64 unwind info version 2 epilog opcodes plus a version 1 entry with exception/terminate handler flags. It wires `.pdata` to `.xdata` manually and supplies function symbols.
- Dependencies/integration/risk/study notes: Important fields are `.xdata` bytes, `.pdata` runtime function entries, and symbol names like `_ZN4RAIID2Ev`, `entry`, `_Unwind_Resume`, `__gxx_personality_seh0`. High-value study case for how raw unwind tables are interpreted and printed, especially newer v2 epilog encodings.
