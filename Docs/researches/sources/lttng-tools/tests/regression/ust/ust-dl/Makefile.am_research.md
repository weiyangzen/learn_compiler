# Research: sources/lttng-tools/tests/regression/ust/ust-dl/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/Makefile.am`
Purpose: builds a dynamic-loading regression environment: `prog`, three shared libraries (`libfoo`, `libbar`, `libzzz`), a tracepoint provider library (`libtp`), and stripped `.so` copies with external debug info plus GNU debuglinks. It is explicitly shared-library and binary-tooling oriented.
Study notes: notable config is `NO_SHARED` gating, `objcopy` rules extracting `.debug` files, and the manual copy of `.libs/*.so` into builddir-visible names. Risks are platform/toolchain dependence around `objcopy`, `dlmopen`, and libtool shared-module behavior.
