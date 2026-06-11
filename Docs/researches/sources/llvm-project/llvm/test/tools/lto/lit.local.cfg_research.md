# Research: sources/llvm-project/llvm/test/tools/lto/lit.local.cfg

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/lto/lit.local.cfg`
Purpose: local test gating for `tools/lto`. Important configuration requires both `ld64_plugin` and X86 support, and disables ASan leak detection because system `ld64` is known not to be leak-free. Integration role is environment conditioning for Darwin LTO tests. Risk is small and mostly tied to feature naming or sanitizer config changes.
