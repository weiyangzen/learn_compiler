# Research: sources/lttng-tools/tests/regression/tools/lttng-ctl/Makefile.am

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/Makefile.am`
- Purpose: Automake fragment for regression tools related to `liblttng-ctl` and UST control protocol fuzzing.
- Important config: only builds when shared libraries and `liblttng-ust-ctl` are available; defines `liblttng-ust-ctl-fuzz.la` and installs two Python noinst scripts.
- Dependencies: `$(UST_CTL_CPPFLAGS)`, `$(UST_CTL_LIBS)`, `$(URCU_LIBS)`, and `$(FORCE_SHARED_LIB_OPTIONS)`.
- Integration role: makes the fuzzing preload library available for the robust-protocol test.
- Risks: entire feature silently disappears under `NO_SHARED` or missing UST control library, so test availability is build-configuration-sensitive.
- Study note: `FORCE_SHARED_LIB_OPTIONS` matters because the library is meant for `LD_PRELOAD`, not normal static linkage.
