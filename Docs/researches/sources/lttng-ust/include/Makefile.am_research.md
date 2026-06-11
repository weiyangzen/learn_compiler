# Research: sources/lttng-ust/include/Makefile.am

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/Makefile.am`
Purpose: Automake install manifest for public headers. Important config is `nobase_include_HEADERS` for shipped API headers and `nobase_nodist_include_HEADERS` for configure-generated headers `lttng/ust-config.h` and `lttng/ust-version.h`. Integration role is packaging the public include surface; risk is that header list order/content defines what downstream code can include.
