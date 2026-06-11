# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/web_content_interactions.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/web_content_interactions.sql`
Purpose: simple extraction of web-content interaction events.

Important symbols/configuration: `chrome_web_content_interactions` reads `process_slice` rows named `Web Interaction`, exposes ID/ts/dur, and extracts `web_content_interaction.type` plus renderer `upid`.

Dependencies: `process_slice`, `extract_arg`; includes `slices.with_context` but does not use its symbols visibly here.

Integration role: minimal normalized interface for InteractionToFirstPaint-style Chrome interactions.

Risks/study notes: comments say one row is the primary/longest event for an interaction, but the implementation simply selects matching slices; any deduplication must already have happened in `process_slice` source data.
