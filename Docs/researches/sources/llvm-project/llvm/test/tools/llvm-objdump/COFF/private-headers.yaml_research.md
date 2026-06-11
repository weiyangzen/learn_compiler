# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/private-headers.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/private-headers.yaml`
- Purpose: COFF/PE header-printing tests for both PE32+ ARM64 and PE32 i386 objects. It validates `llvm-objdump -p` formatting of file characteristics, DLL characteristics, optional header fields, and data-directory entries.
- Dependencies/integration/risk/study notes: The visible schema is almost entirely `OptionalHeader` plus section table metadata; the second document intentionally sets many characteristic bits to cover textual decoding. Study note: this is formatting coverage, but it indirectly documents LLVM’s mapping from bitfields to human-readable header names.
