# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m55-storefwd.s

Source group: `group-007062-d240ab357a38`
Grouped report: `Docs/researches/groups/group-007062-d240ab357a38_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m55-storefwd.s`

Purpose: targeted timeline regression for store-forwarding behavior from MVE producers into `vstrb.8` stores on Cortex-M55. The comments split instructions into those that should forward cleanly and those that should not.

Important symbols/configuration: `RUN:` uses `llvm-mca ... -timeline` instead of `-instruction-tables`, so this file checks whole-block execution metrics, per-instruction table rows, resource totals, the timeline view, and average wait-time summaries. The producer set includes arithmetic/FP ops (`vadd`, `vmul`, `vfma`, `vmullb`, `vcvtt/waswo` to f32), while the non-forwarding set is mainly narrowing/packing/rounding ops (`vmovn`, `vqmovn`, `vshr*n`, `vqshr*n`, `vrshr*n`, `vcvtt/waswo` to f16).

Dependencies/integration role: this is an integration-style microarchitectural regression rather than just a static table check. It ties together latency, store issuance, resource balance (`M55UnitLoadStore` plus both vector ALUs), and timeline sequencing to verify a specific forwarding assumption in the M55 model.

Risks: timeline tests are especially fragile because any scheduler, retire, or formatting change can break them. The distinction between forwardable and non-forwardable producers is encoded indirectly via latency/timeline spacing, so subtle model edits can invalidate many downstream expectations at once. The block-level totals (`6401` cycles, throughput `40.0`) are high-signal but brittle.

Study notes: forwardable producers all retire into the store without extra visible waiting despite some having latency `2`; the non-forwardable narrowing/conversion producers are modeled with latency `3`, and the timeline shows their extra execute span before the following store dispatch. This file is the best compact reference for how the M55 backend currently models store forwarding exceptions for MVE result formats.
