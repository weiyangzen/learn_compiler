# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/adc-sequence-readadvance.s

Source group: `group-007098-c0768afe06f9`
Grouped report: `Docs/researches/groups/group-007098-c0768afe06f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/adc-sequence-readadvance.s`
Purpose: BtVer2 timeline test for a single memory-source `adc` repeated across iterations, with emphasis on read-advance/scheduling behavior.

Important configuration/symbols:
- `RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=btver2 -iterations=4 -timeline`
- Sole instruction: `adc 4(%rsp), %eax`.

Dependencies/integration:
- Depends on the BtVer2 scheduler/resource model and timeline output.
- Validates a specific microarchitectural behavior: a 1-uOp memory `adc` with 4-cycle latency still occupies both ALUs plus `JLAGU` in the model.

Risks:
- The interesting part is the timeline pattern, not just headline throughput; scheduler tweaks could change queueing even if instruction info stays constant.
- Resource usage is somewhat non-obvious for a single-uOp instruction and could regress if fused modeling changes.

Study notes:
- Modeled as 1 uOp, 4 latency, 1.0 throughput, load-only.
- Per iteration pressure hits `JALU0`, `JALU1`, and `JLAGU`.
- Timeline shows growing queue delay across iterations, which is the core behavior being pinned down.
