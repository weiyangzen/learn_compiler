# Research: sources/lttng-ust/include/lttng/ust-config.h.in

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-config.h.in`
Purpose: template for the generated public config header. Visible configuration is only the optional `LTTNG_UST_HAVE_SDT_INTEGRATION` toggle, with a comment noting manual generation for control over contents. Integration role is feeding tracepoint SDT/SystemTap support decisions; risk is intentionally narrow configuration surface.
