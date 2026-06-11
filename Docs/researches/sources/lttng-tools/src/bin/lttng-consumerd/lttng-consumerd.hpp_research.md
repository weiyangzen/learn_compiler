# Research: sources/lttng-tools/src/bin/lttng-consumerd/lttng-consumerd.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-consumerd/lttng-consumerd.hpp`
Purpose: small public header for consumerd globals and exported type query. Symbols/config: `NR_LTTNG_CONSUMER_READY`, `lttng_consumer_ready`, `tracing_group_name`, `extern "C" LTTNG_EXPORT lttng_consumer_get_type()`. Depends on `<common/consumer/consumer.hpp>`. Integration role: supports cross-file access and test `dlsym` of consumer type. Risks/study notes: exported C linkage is an ABI choice explicitly made for tests.
