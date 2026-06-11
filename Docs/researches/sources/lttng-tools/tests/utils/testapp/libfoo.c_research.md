# Research: sources/lttng-tools/tests/utils/testapp/libfoo.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libfoo.c`
**Purpose:** shared library with an SDT probe in a regular shared object and a second overridable function. **Key symbols:** `FOOBAR_TP_IN_SHARED_OBJECT()` in `foo_function`, empty `overridable_function`, `LTTNG_EXPORT`, and the “include `sdt.h` first” comment. **Deps/integration:** used by `userspace-probe-sdt-binary.c`, with `overridable_function` designed to be replaced by `LD_PRELOAD`ed `libzzz`. **Risks/study:** compare with header signatures; probe inclusion-order comment matters for semaphore generation behavior.
