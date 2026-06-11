# Research: sources/perfetto/src/trace_redaction/collect_clocks.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_clocks.h`
- Purpose: declares the clock metadata collector used to normalize across data-source clock domains.
- Important symbols: `CollectClocks`, helper methods, mutable `std::vector<ClockTimestamp> clock_snapshot_`.
- Dependencies: `trace_redaction_framework.h`.
- Integration role: collector-stage primitive; explicitly separate from transform stage because redacted trace should preserve original timestamp encoding.
- Risks/study notes: header documents the design constraint that timeline computations need normalized clocks even though output packets should remain unnormalized.
