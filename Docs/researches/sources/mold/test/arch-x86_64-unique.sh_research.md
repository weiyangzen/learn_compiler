# Research: sources/mold/test/arch-x86_64-unique.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-unique.sh`
Covers `-unique='*foo*'` section-splitting. Matching `.data.foo.*` sections stay distinct while nonmatching `.data.bar.*` merge into generic `.data`. This exercises section grouping overrides.
