# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/wattson/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/wattson/tests.py`
Purpose: large integration suite for Wattson energy-estimation stdlib modules. Important symbols include modules like `wattson.estimates`, `wattson.device_infos`, `wattson.cpu.hotplug`, `wattson.tasks.*`, and many internal views such as `_system_state_mw`, `_w_independent_cpus_calc`, `_idle_transition_cost`, `_gapless_hotplug_slices`, `_all_irqs_flattened_slices`, and `_gpu_estimates_w_tasks_attribution`. Dependencies are numerous real trace fixtures covering DSU PMU, suspend, VM, GPU, TPU, hotplug, and multi-static-curve scenarios. Integration role is end-to-end validation of power model assembly, idle/suspend handling, attribution, and platform-specific quirks. Risks/study notes: these are heavy golden tests tied to calibrated device data; they are excellent for regression detection but expensive to update if model coefficients or fixture formats change.
