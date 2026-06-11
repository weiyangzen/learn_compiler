# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-all-stats.s

Source group: `group-007013-75a3c7db4660`
Grouped report: `Docs/researches/groups/group-007013-75a3c7db4660_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-all-stats.s`
Purpose: validates the `--all-stats` report on Cortex-A55 for a mixed load/MAC/address-update/store loop fragment.

Important symbols/configuration: `RUN` uses `--all-stats --iterations=2`. The kernel is `ldr`, `ldr`, `madd`, `add`, `subs`, `str`. Checks cover instruction info, dynamic dispatch stall cycles, dispatch-width histograms, scheduler usage, register-file stats, and resource pressure. Notable expected values: `ldr w4, [x2], #4` is 2 uOps, `madd` has latency 4 on `CortexA55UnitMAC`, and RAT stalls dominate (`8`, 47.1%).

Dependencies/integration role: depends on richer `llvm-mca` statistics output, not just throughput/timeline. This is an integration test for the stats pipeline: dispatch stalls, register mapping counts, and per-resource accounting must all agree with the A55 model for the same instruction stream.

Risks: broader surface area makes it fragile against output schema changes and scheduler-model tweaks. Since `--all-stats` prints many derived counters, unrelated internal accounting changes can break the test even when top-line cycles stay close.

Study notes: this file is useful for understanding how `llvm-mca` explains slowdown, not just that slowdown exists. The expected bottleneck is register availability rather than queue fullness or structural hazards, and the per-resource table cleanly maps the loop to load, MAC, ALU, and store units.
