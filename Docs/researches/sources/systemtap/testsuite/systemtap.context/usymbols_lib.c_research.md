# Research: sources/systemtap/testsuite/systemtap.context/usymbols_lib.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.context/usymbols_lib.c`
- Purpose/integration: shared-library companion to `usymbols.c`; `lib_main()` registers `lib_handler` with `signal(SIGFPE, ...)`.
- Key points/risks/study: this gives a library-resident handler address to contrast with the main executable case; implementation is intentionally tiny so symbol source is unambiguous.
