# Research: sources/llvm-project/llvm/lib/XRay/LogBuilderConsumer.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/LogBuilderConsumer.cpp`
- Purpose: implements simple FDR record consumers: one that stores records and one that pipelines visitors.
- Key symbols/config: `LogBuilderConsumer::consume`, `PipelineConsumer::consume`, null-record rejection, and `joinErrors` accumulation.
- Dependencies/integration: depends on `FDRRecordConsumer.h`; used to collect produced records or fan them out through multiple visitors.
- Risks/study notes: `PipelineConsumer` reuses the same moved-in record across visitors correctly via `R->apply`, but any visitor side effects are shared and ordered.
