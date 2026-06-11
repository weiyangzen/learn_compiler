# Research: sources/lttng-tools/tests/regression/tools/lttng-ctl/liblttng-ust-ctl-fuzz.cpp

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/liblttng-ust-ctl-fuzz.cpp`
- Purpose: preloadable wrapper library that fuzz-injects `lttng_ust_ctl_unknown_command()` before real UST control operations.
- Important symbols: macro metaprogramming (`MAP`, `MAP_CURRYING`, `DEFINE_WRAPPER`), `lazy_initialize()`, `call_wrapper()`, and the set of wrapped `lttng_ust_ctl_*` functions.
- Dependencies: `dlsym(RTLD_NEXT, ...)`, `<lttng/ust-ctl.h>`, exported LTTng UST SIGBUS state, and the unknown-command robustness path in the client.
- Integration role: turns every wrapped control call into an ABI/protocol resilience test without changing daemon code.
- Risks: assumes concurrent `dlsym()` calls return the same address; only wrappers listed at the bottom are fuzzed, so new UST control entry points need manual coverage; assertions make failures fatal.
- Study note: the library is more about systematic interposition than random fuzzing.
