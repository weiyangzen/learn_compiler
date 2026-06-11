# Research: sources/lttng-tools/tests/utils/testapp/libbar.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libbar.c`
**Purpose:** shared-library helper containing an SDT probe call site intended to be reached via `dlopen`/`dlsym`. **Key symbols:** inclusion order `<sys/sdt.h>` before `foobar_provider.h`, exported `bar_function`, and `FOOBAR_TP_IN_DLOPEN()`. **Deps/integration:** participates in `userspace-probe-sdt-binary.c` to test late-loaded probe discovery. **Risks/study:** implementation returns `void`, so compare with the header for ABI consistency.
