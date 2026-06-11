# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/partially-overlapping-group-resources.s

Source group: `group-007172-35de0162128f`
Grouped report: `Docs/researches/groups/group-007172-35de0162128f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/partially-overlapping-group-resources.s`

Purpose: regression test for issue `#108157`, where `llvm-mca` previously crashed while issuing instructions that consume partially overlapping resources.

Important symbols/configuration:
- Uses `.intel_syntax`.
- Minimal reproducer sequence:
  - `vpconflictd zmm0, zmm3`
  - `kxnorw k1, k1, k1`
  - `vpxord zmm1, zmm1, zmm1`
- `RUN:` executes `llvm-mca` for `znver4` with a one-iteration timeline and validates the full report with `FileCheck`.

Dependencies/integration role:
- Depends on `llvm-mca`’s `ResourceManager` issue logic and Zen 4 resource-group definitions.
- This is a crash-regression test first, with performance numbers as the stable observable signature of the fixed behavior.

Visible study notes:
- `vpconflictd` is modeled as `4` uOps, latency `6`, throughput `1.50`, with FP-unit pressure spread across `Zn4FP0..3`.
- `kxnorw` is `1` uOp, latency `1`, throughput `0.50`, but its pressure lands almost entirely on `Zn4FP2` and marginally on `Zn4FP3`, which is the visible “partially overlapping resource” case.
- `vpxord zmm1, zmm1, zmm1` is modeled as `1` uOp, latency `0`, throughput `0.17`, and shows no listed resource pressure, consistent with a zero-idiom-style special case in the model.
- Timeline confirms analysis completes cleanly and that `kxnorw` waits behind earlier resource use instead of triggering a crash.

Risks:
- The test only covers one reproducer; other partially overlapping resource combinations may still regress elsewhere.
- Because it checks exact pressure fractions and timeline states, unrelated tuning of Zen 4 vector/mask resources could require updates.
