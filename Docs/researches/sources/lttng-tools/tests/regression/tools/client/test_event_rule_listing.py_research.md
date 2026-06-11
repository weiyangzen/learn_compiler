# Research: sources/lttng-tools/tests/regression/tools/client/test_event_rule_listing.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/client/test_event_rule_listing.py`
- Small regression that ensures multiple UST recording rules that differ only by log-level rule type are preserved and listed distinctly.
- Key objects are `LogLevelRuleExactly`, `LogLevelRuleAsSevereAs`, and three `UserTracepointEventRule` instances; success is a count of matching rules returned by `channel.recording_rules`.
- Depends on `lttngtest` session/channel abstractions rather than raw CLI parsing.
- Visible risks/study notes: the script carries many unused imports, launches a test application it never drives, and verifies rule presence only structurally, not via emitted events.
