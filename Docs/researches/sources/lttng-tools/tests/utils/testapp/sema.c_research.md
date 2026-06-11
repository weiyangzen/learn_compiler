# Research: sources/lttng-tools/tests/utils/testapp/sema.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/sema.c`
**Purpose:** emits an SDT probe guarded by a semaphore. **Key symbols:** deliberate reversed include order (`foobar_provider.h` before `<sys/sdt.h>`) and `FOOBAR_TP_WITH_SEMAPHORE()`. **Deps/integration:** called from `userspace-probe-sdt-binary.c` to exercise semaphore-protected SDT handling. **Risks/study:** inclusion order is the whole point here; changing it alters generated probe semantics.
