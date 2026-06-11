# Research: sources/lttng-ust/include/lttng/ust-endian.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-endian.h`
Purpose: OS-specific endian and byteswap adapter. It maps platform headers to namespaced macros like `lttng_ust_bswap_16`, `LTTNG_UST_BYTE_ORDER`, `LTTNG_UST_LITTLE_ENDIAN`, and `LTTNG_UST_FLOAT_WORD_ORDER`, supporting Linux/Cygwin and FreeBSD only. Integration role is field encoding and metadata generation; risk is explicit lack of support for other OSes.
