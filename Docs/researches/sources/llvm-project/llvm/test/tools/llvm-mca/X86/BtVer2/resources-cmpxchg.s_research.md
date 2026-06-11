# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-cmpxchg.s

Source group: `group-007100-b16890c66fee`
Grouped report: `Docs/researches/groups/group-007100-b16890c66fee_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-cmpxchg.s`
- Purpose: regression coverage for wide compare-and-exchange instructions on BtVer2: `cmpxchg8b`, `cmpxchg16b`, and locked variants.
- Key configuration: all four instructions are memory-only and checked for both `MayLoad` and `MayStore`; unlike many other files, the interesting dimension is atomicity/locking rather than operand-width families.
- Visible behavior: plain `cmpxchg8b`/`cmpxchg16b` are already expensive at 18/28 uOps, with locked forms preserving uOp count but massively increasing latency and reciprocal throughput. Resource pressure is concentrated in `JALU0`, `JALU1`, `JLAGU`, and `JSAGU`.
- Dependencies and integration: exercises the BtVer2 memory/atomic scheduling model inside `llvm-mca`; this is ABI/tooling-relevant because these instructions are synchronization primitives and backend mis-modeling can skew performance analysis.
- Risks: atomic instructions are highly model-sensitive, and lock-prefixed timing is especially easy to oversimplify. This file will churn if LLVM refines how serialized memory behavior is represented.
- Study notes: the clear takeaway is that locking is modeled primarily as a memory-system penalty, not as extra decoded work, and `cmpxchg16b` is materially more expensive than `cmpxchg8b` even without `lock`.
