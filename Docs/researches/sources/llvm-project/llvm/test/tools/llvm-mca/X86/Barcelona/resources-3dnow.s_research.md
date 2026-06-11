# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-3dnow.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-3dnow.s`
Large instruction-table sweep for Barcelona 3DNow!/MMX opcodes, including arithmetic, conversions, reciprocal refinements, `prefetch/prefetchw`, `pswapd`, and `femms`. Integration role is legacy ISA coverage for exact uOp/latency/resource signatures; biggest risks are model drift in rarely used opcodes and the heavyweight side-effecting `femms` entry.
