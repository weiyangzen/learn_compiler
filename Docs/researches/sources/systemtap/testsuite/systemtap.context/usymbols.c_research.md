# Research: sources/systemtap/testsuite/systemtap.context/usymbols.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.context/usymbols.c`
- Purpose/integration: main executable side of a symbolization test; registers `main_handler` via `signal(SIGFPE, ...)` and then calls `lib_main()`.
- Key points/risks/study: depends on the paired library TU and signal APIs; comments explain the real goal: getting userspace handler addresses into the kernel so probes can symbolize both main-executable and shared-library handlers; PLT-vs-real-symbol resolution is the core study point.
