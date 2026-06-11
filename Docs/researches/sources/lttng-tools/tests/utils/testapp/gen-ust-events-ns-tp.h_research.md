# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns-tp.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns-tp.h`
**Purpose:** schema for namespace-inode tracing. **Key symbols:** provider `tp`, event `tptest(ino_t ns_ino)` with `ctf_integer(ino_t, ns_ino, ns_ino)`. **Deps/integration:** depends on `<sys/types.h>` for `ino_t` and standard LTTng headers. **Risks/study:** very small schema; event payload directly reflects namespace inode identity.
