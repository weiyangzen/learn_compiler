# Research: sources/lttng-tools/tests/utils/testapp/userspace-probe-sdt-binary.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/userspace-probe-sdt-binary.c`
**Purpose:** integration binary exercising several SDT scenarios: in-binary probes, probe arguments, probe calls in linked shared objects, `dlopen`ed objects, `LD_PRELOAD` override, and semaphore-protected probes. **Key symbols:** `FOOBAR_TP1`, `FOOBAR_TP2`, `FOOBAR_TP_WITH_ARG(42)`, `foo_function()`, `dlopen("libbar.so")`, `overridable_function()`, `sema_function()`. **Deps/integration:** ties together `foobar_provider.h`, `libfoo.h`, `sema.h`, and dynamic loader APIs. **Risks/study:** assumes `libbar.so` is loadable at runtime and casts `dlsym` to `void (*)(void)`; this binary is the central SDT behavior exerciser.
