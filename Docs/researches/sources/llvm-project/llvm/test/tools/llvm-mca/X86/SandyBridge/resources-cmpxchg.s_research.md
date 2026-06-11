# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-cmpxchg.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-cmpxchg.s`
- Purpose: checks scheduler data for `cmpxchg8b`/`cmpxchg16b`, with and without the `lock` prefix.
- Important configuration: Sandy Bridge `llvm-mca` instruction-table run; every form is expected as `3` uOps, `6` latency, `1.00` throughput, and all are marked as both load and store.
- Dependencies and integration: depends on correct parsing/printing of `lock`-prefixed instructions and on llvm-mca modeling these atomic read-modify-write operations as using store port `SBPort4` plus load ports `SBPort23`.
- Risks: the identical expectations for locked and unlocked forms reflect llvm-mca’s local scheduling abstraction, not real memory-system serialization costs; that makes the test useful for table stability but limited for performance realism. Readers can easily overinterpret these numbers as full atomic behavior.
- Study notes: this file is mainly about backend resource bookkeeping for RMW ops rather than architectural semantics.
