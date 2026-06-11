# Research: sources/lttng-ust/include/lttng/ust-api-compat.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-api-compat.h`
Purpose: source-compatibility gate. Key configuration is `LTTNG_UST_COMPAT_API_VERSION`, defaulting to `0`, and the helper macro `LTTNG_UST_COMPAT_API(major)` used throughout the public headers to expose or suppress legacy aliases. Integration role is centralized compatibility policy; risk is that changing the default affects a large amount of preprocessor surface.
