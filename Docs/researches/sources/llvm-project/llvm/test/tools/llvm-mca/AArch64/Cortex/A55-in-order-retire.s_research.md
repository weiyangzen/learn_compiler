# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-in-order-retire.s

Source group: `group-007015-61245603e898`
Grouped report: `Docs/researches/groups/group-007015-61245603e898_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-in-order-retire.s`
Purpose: regression test for `llvm-mca`’s AArch64 Cortex-A55 model, specifically in-order retire behavior when a long-latency `sdiv` is followed by independent `add` instructions.

Important symbols/configuration:
- `RUN:` executes `llvm-mca -mtriple=aarch64 -mcpu=cortex-a55 --all-stats --all-views --iterations=2`.
- `FileCheck` assertions validate whole-model output: totals, dispatch/IPC, stall categories, resources, timeline, and wait-time tables.
- Instruction mix is minimal: one `sdiv w12, w21, w0` plus five integer `add`s.

Dependencies:
- Depends on the Cortex-A55 scheduling/resource model inside `llvm-mca`.
- Depends on generated `CHECK` lines from `utils/update_mca_test_checks.py`.
- Uses LLVM test harness conventions: `RUN:` and `FileCheck`.

Integration role:
- Locks down expected retire/dispatch serialization effects from an 8-cycle divider op on an in-order core.
- Verifies that integer adds stay single-uop, use ALU resources evenly, and do not introduce scheduler queue usage.
- The `GROUP` stall count of `1` is part of the expected static dispatch grouping behavior.

Risks:
- Highly coupled to exact `llvm-mca` text formatting and microarchitectural modeling; harmless model text changes will break it.
- Because values are fully enumerated, any retuning of latency/resource pressure for `sdiv` or `add` will require bulk check regeneration.

Study notes:
- Good “small signal” test: easy to read, isolates divider occupancy (`CortexA55UnitDiv = 8.00`) from ALU pressure.
- Timeline shows no scheduler waiting; the interesting effect is retire/dispatch pacing, not dependency stalls.
