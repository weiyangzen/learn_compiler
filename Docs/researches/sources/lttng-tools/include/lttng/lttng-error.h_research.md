# Research: sources/lttng-tools/include/lttng/lttng-error.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/lttng-error.h`
Large public error-code registry for liblttng-ctl and related tools. `enum lttng_error_code` mixes historical integer assignments, public API errors, daemon/tracer/consumer failures, and a few backward-compatibility aliases; `lttng_strerror()` is the human-facing decoder. Integration-wise this is central ABI: many older APIs return raw ints equal to negated enum values. Risks are high because values are effectively frozen, documentation must track cross-component semantics, and not every code is meaningful for every call site.
