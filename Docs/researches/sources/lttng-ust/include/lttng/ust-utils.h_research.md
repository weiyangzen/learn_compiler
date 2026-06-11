# Research: sources/lttng-ust/include/lttng/ust-utils.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-utils.h`
Purpose: generic utility macros used throughout the public headers. Key symbols include stringify helpers, signed/integer/pointer type detection, `lttng_ust_field_array_element_type_is_supported`, build/runtime bug macros, and alignment helpers `lttng_ust_offset_align` and `_floor`. Integration role is compile-time validation and low-level arithmetic for the tracepoint generator and ring buffer code; risk is that the C implementation of pointer-type detection does not support opaque pointer types, as the comment notes.
