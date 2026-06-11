# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/cpu_cluster_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/cpu_cluster_tests.py`
- Purpose: stdlib tests for Android CPU cluster classification.
- Important symbols: `CpuClusters(TestSuite)`, `android.cpu.cluster_type` module, result table `android_cpu_cluster_mapping`.
- Dependencies/integration: uses inline `cpu_info` packets with capacities/frequencies to validate cluster-type inference (`little`, `medium`, `big`, or null).
- Risks/study notes: explicitly covers unsupported cardinalities and insufficient data; inference falls back from capacity to frequencies when capacity is absent.
