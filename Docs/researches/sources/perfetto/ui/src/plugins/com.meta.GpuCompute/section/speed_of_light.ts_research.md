# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/speed_of_light.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/speed_of_light.ts`
Purpose: registers “Speed of Light Throughput” and well-known roles for duration/cycles/frequency/throughput metrics. Key symbols: `registerWellKnownMetric(...)`, two vendor-flavored tables, and required throughput rows like `sm__throughput...` or `SQ_BUSY_CYCLES_avr`. Dependencies/integration: foundational section for toolbar summaries and classification of compute vs memory pressure. Risks/study notes: mixes NVIDIA-like and AMD-like metric namespaces in one section; duplicated descriptions suggest parallel vendor paths rather than one unified schema.
