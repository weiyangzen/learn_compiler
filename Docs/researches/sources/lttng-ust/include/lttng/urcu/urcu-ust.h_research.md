# Research: sources/lttng-ust/include/lttng/urcu/urcu-ust.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/urcu/urcu-ust.h`
Purpose: public URCU facade for LTTng-UST. It includes pointer publication headers and either maps read-side APIs to static inline implementations under `_LGPL_SOURCE` or declares extern wrappers, plus synchronization/fork/thread registration functions. Integration role is the stable top-level include for URCU use from UST clients; risk is behavior/performance differences depending on `_LGPL_SOURCE`.
