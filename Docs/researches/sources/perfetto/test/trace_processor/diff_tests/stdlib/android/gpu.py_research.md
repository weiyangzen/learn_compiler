# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/gpu.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/gpu.py`
- Purpose: stdlib tests for GPU memory, frequency, and Mali power-state modules.
- Important symbols: `AndroidGpu(TestSuite)`, modules `android.gpu.memory`, `android.gpu.frequency`, `android.gpu.mali_power_state`.
- Dependencies/integration: uses both synthetic metric traces and real trace fixtures; queries derived interval tables rather than raw counters.
- Risks/study notes: output ordering is not globally sorted in `test_memory_gpu_per_process`, implying consumers should not assume ordering unless they request it.
