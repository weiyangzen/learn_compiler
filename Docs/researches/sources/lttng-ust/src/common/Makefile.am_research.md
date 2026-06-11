# Research: sources/lttng-ust/src/common/Makefile.am

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/Makefile.am`
Purpose: defines the internal common-layer build products and private headers. It exposes many internal headers, builds convenience libraries (`libcounter`, `libringbuffer`, `libcommon`, `libustcomm`, etc.), adds `-lrt` and optional `-lnuma`, and tags each library with `UST_COMPONENT` for logging/component identity. Integration role is central: nearly all core shared runtime pieces are assembled here before being linked into higher-level libraries. Risks: headers marked `noinst_HEADERS` still include ABI-relevant symbols, and NUMA/RT linkage choices here materially affect runtime behavior.
