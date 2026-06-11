# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-cmpxchg.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-cmpxchg.s`
Compact instruction-table test for `cmpxchg8b/16b`, with and without `lock`, all modeled here as 3-uOp read-modify-write operations with identical latency and port usage. Integration role is ABI/tooling-relevant because these are atomic primitives; risk is any future distinction between locked/unlocked or 8B/16B forms would need this test updated.
