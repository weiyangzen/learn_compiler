# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter_unittest.cc`
Purpose: exercises filter semantics across empty config, ordered rule precedence, size edge cases, wildcard empty-prefix rules, and atrace parsing failure modes. The tests make explicit that rule order matters and unmatched input is allowed.

Important coverage: atrace tests validate required `|pid|` structure, numeric PID enforcement, and matching only after the PID component. Risks/study notes: `AtraceRuleTypeDoesntMatch` contains two `set_type` calls and no `set_prefix`, so it mainly confirms non-matching behavior rather than validating intended field population; otherwise coverage is focused and behavior-driven.
