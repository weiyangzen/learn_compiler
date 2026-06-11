# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/cortex-a57-carryover.s

Source group: `group-007059-27c0757fc52c`
Grouped report: `Docs/researches/groups/group-007059-27c0757fc52c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/cortex-a57-carryover.s`
Purpose: a targeted regression test for PR50174 around zero-uOp instructions in repeated timelines.

Important symbols/configuration: `RUN` uses `-mtriple=thumbv7-gnueabihf-linux -mcpu=cortex-a57 -timeline -iterations=10`. The body is only `pop {r3, r4, r5, r6, r7, pc}` followed by `nop`. Checks assert that `pop` is 8 uOps and `nop` is 0 uOps, with total 80 uOps over 10 iterations and a stable timeline.

Dependencies: depends on Cortex-A57 scheduling data, thumb-mode decoding, `llvm-mca`’s timeline engine, and `FileCheck`.

Integration role: guards against carryover/accounting bugs where a zero-resource, zero-uOp `nop` could corrupt the next iteration’s scheduling or retirement accounting.

Risks: narrow by design; it only covers one multi-uOp load-like instruction followed by one zero-uOp instruction. If the underlying bug reappears in a different pattern, this test would not catch it.

Study notes: the timeline is the point here. `nop` still appears in dispatch/retire visualization even though it consumes no modeled resources, so this file is about bookkeeping correctness more than instruction semantics.
