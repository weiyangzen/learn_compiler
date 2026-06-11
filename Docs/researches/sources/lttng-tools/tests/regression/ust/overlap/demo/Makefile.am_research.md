# Research: sources/lttng-tools/tests/regression/ust/overlap/demo/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/demo/Makefile.am`
Purpose: builds the overlap demo program plus two noinst shared provider libraries when shared-library support is available. It explicitly forces libtool shared-module flags for otherwise static-only noinst libraries.
Study notes: key config is `NO_SHARED` gating, `FORCE_SHARED_LIB_OPTIONS`, and the separation between `liblttng-ust-provider-ust-tests-demo.la` and `...demo3.la`. This file is ABI/tooling-relevant because it controls dynamic-linking shape; risks are shared/static configuration drift and warning suppressions masking tracepoint-header issues.
