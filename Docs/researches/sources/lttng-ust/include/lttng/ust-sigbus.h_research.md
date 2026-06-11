# Research: sources/lttng-ust/include/lttng/ust-sigbus.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-sigbus.h`
Purpose: SIGBUS recovery state definitions for mapped-buffer access. Key symbols are `struct lttng_ust_sigbus_range`, `struct lttng_ust_sigbus_state`, `DEFINE_LTTNG_UST_SIGBUS_STATE()`, and the `initial-exec` TLS declaration of `lttng_ust_sigbus_state`. Integration role is giving the executable ownership of the TLS object so signal handlers can safely use it; risk is that consumers must define the TLS variable themselves.
