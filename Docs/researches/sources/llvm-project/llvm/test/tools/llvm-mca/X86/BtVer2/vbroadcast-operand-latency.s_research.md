# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/vbroadcast-operand-latency.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/vbroadcast-operand-latency.s`
- Purpose: verifies operand/address latency handling for `vbroadcastss` from memory, using an `leaq` producer for the address.
- Important configuration: `-timeline -timeline-max-iterations=3`; `leaq` is one uop, `vbroadcastss` is modeled as two uops with latency 6 and throughput 2.0, and the resource checks spread pressure across FP pipelines plus one AGU.
- Dependencies and integration: depends on BtVer2 AVX scheduling, especially how address-generation latency feeds a memory broadcast and how 256-bit broadcast decomposes into micro-ops.
- Risks: fragile if LLVM changes AVX uop decomposition, address-read advance, or port mapping for broadcasts.
- Study notes: this is a targeted latency test more than a generic AVX test. The timeline shows `vbroadcastss` not starting until the LEA-produced address is ready, which is the core behavior being guarded.
