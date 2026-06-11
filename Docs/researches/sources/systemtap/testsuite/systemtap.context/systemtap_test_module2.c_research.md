# Research: sources/systemtap/testsuite/systemtap.context/systemtap_test_module2.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.context/systemtap_test_module2.c`
- Purpose/integration: kernel module 2 providing probeable exported functions; includes nested call chain `yyy_func1 -> yyy_func2 -> yyy_func3 -> yyy_func4` plus typed argument test functions.
- Key points/risks/study: depends on kernel export machinery and `noinline`; `asm("")` blocks keep bodies non-empty; notable quirk is `yyy_int64` returning `int` even though its parameters are `int64_t`, so truncation is possible and probably acceptable for a probe fixture.
