# Research: sources/lttng-ust/include/lttng/ust-clock.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-clock.h`
Purpose: callback-based trace clock override API. Key symbols are callback typedefs for read/frequency/UUID/name/description, paired set/get functions for each, `LTTNG_UST_UUID_STR_LEN`, and `lttng_ust_enable_trace_clock_override()`. Integration role is allowing external code to replace the default trace clock; risk is that callers must provide a coherent clock model, but threading/lifetime semantics are not visible here.
