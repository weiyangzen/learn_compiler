# Research: sources/lttng-tools/tests/utils/testapp/libzzz.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libzzz.c`
**Purpose:** preloadable override library whose `overridable_function` emits an alternate SDT probe. **Key symbols:** `FOOBAR_TP_IN_LDPRELOAD()`. **Deps/integration:** meant to replace `libfoo`’s empty `overridable_function` in `userspace-probe-sdt-binary.c`. **Risks/study:** useful for studying symbol interposition effects on probe resolution.
