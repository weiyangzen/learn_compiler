# Research: sources/lttng-tools/tests/regression/ust/namespaces/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/namespaces/Makefile.am`
Purpose: packages `test_ns_contexts` and `test_ns_contexts_change` shell tests. Like sibling makefiles, it exists mainly to support `make dist` and OOT builds.
Study notes: no build logic beyond copying scripts. Risk is administrative: adding/removing namespace tests requires keeping both script lists aligned.
