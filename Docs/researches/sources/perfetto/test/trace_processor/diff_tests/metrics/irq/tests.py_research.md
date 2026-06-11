# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/irq/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/irq/tests.py`
Purpose: smoke-test for IRQ runtime metric. Important symbols: `IRQ.test_irq_runtime_metric`, `Metric('android_irq_runtime')`, trace asset `irq_runtime_metric.textproto`, golden `irq_runtime_metric.out`. Dependencies/integration: pure harness wrapper. Risks/study notes: source gives no algorithm detail; inspect golden/metric SQL for semantics.
