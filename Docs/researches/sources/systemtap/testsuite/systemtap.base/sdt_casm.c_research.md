# Research: sources/systemtap/testsuite/systemtap.base/sdt_casm.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/sdt_casm.c`
- Purpose/integration: exercises the inline-assembly SDT API rather than the higher-level C macros; emits one zero-arg probe, one templated one-arg probe, and one probe with an explicit custom operand template.
- Key points/risks/study: depends on `sys/sdt.h`, especially `STAP_PROBE_ASM`, `STAP_PROBE_ASM_TEMPLATE`, and `STAP_PROBE_ASM_OPERANDS`; `probe2` is the most interesting case because it names operands (`[ARG1]`, `[ARG2]`) and hardcodes the template, so this is mainly a parser/operand-lowering test.
