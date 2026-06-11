# Research: sources/lttng-modules/include/lttng/tracer.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/tracer.h`
Top-level tracer constants and cross-cutting definitions. It carries module version identifiers, CTF/TSDL metadata constants, alignment helper `lttng_alignof`, metadata timeout, and record flag space extension.
Dependencies include clock/compiler wrappers, vmalloc, tracer-core, and `events.h`, so it sits near the center of the include graph. Risks are mostly ABI/format related: constants like `CTF_SPEC_*`, `LTTNG_RFLAG_*`, and `LTTNG_MAX_SMALL_SIZE` shape interoperability with metadata and ring-buffer record handling.
