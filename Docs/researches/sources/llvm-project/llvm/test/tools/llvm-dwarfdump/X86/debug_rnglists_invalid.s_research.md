# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_rnglists_invalid.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_rnglists_invalid.s`
- Purpose/role: mixed good-and-bad parser test for `.debug_rnglists`, ensuring errors are precise and later good tables still dump.
- Key points: failure cases include too-small header length, bad version, unsupported address/segment sizes, impossible offset-entry count, truncated encodings, unknown encoding, missing end-of-list, and overlong declared table length. This is the main negative coverage file for rnglists parser robustness.
