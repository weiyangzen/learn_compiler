# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512dq.s

Source group: `group-007138-ba7ad5473562`
Grouped report: `Docs/researches/groups/group-007138-ba7ad5473562_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512dq.s`
Purpose: broad llvm-mca coverage for Sapphire Rapids AVX-512DQ and related mask-register operations. This is a large golden test for instruction-table metrics and per-port resource pressure across scalar mask ops, vector logical ops, broadcasts, conversions, inserts/extracts, classification, range/reduce ops, and `vpmullq`.

Important symbols/configuration: the file starts with mask-register ops (`kadd*`, `kand*`, `kmovb`, `kshift*`, `ktest*`, `kxor*`) and then covers many EVEX ZMM/XMM/YMM forms with memory, broadcast, masking, zero-masking, and `{sae}` where supported. The `CHECK` blocks lock in several model facts visible in the prompt: mask ALU ops are mostly single-uop; load/store `kmovb` variants expose memory-port/store-port behavior; simple boolean vector ops (`vand*`, `vor*`, `vxor*`) are cheap 0.50-throughput operations; conversion/range/reduce ops are generally 1-uop or 2-uop with predictable extra load cost; `vpmullq` is one of the more expensive compute ops here at 3 uops / 15-cycle latency. Resource sections tie these expectations to `SPRPort00`..`SPRPort10`.

Dependencies/integration role: depends on llvm-mca’s Sapphire Rapids scheduling database, X86 EVEX syntax support, and FileCheck output layout. Within LLVM tests this is a dense regression surface for performance-model edits touching AVX-512DQ, mask-register execution, or port mappings.

Risks/study notes: because this file spans many unrelated instruction families, scheduler retunes can produce very large, noisy diffs. It validates modeled throughput/port usage rather than architectural correctness, so passing does not prove semantic execution. Best used as a reference map for Sapphire Rapids modeling patterns: register-only logical ops split cleanly across compute ports, memory forms add the usual load-port `0.33` increments, stores hit dedicated store ports, and `{k}`/`{z}`/`{sae}` often preserve the same core resource shape unless a load/store path changes.
