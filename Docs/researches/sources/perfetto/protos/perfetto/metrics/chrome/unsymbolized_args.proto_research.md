# Research: sources/perfetto/protos/perfetto/metrics/chrome/unsymbolized_args.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/unsymbolized_args.proto`
Purpose: Chrome-specific analogue of `UnsymbolizedFrames`, but for trace-event arguments instead of stack frames. Key symbols: `ChromeUnsymbolizedArgs.Arg` with `module`, `build_id`, `address`, and `google_lookup_id`. Dependencies/integration: exposed as extension `chrome_unsymbolized_args`. Risks/study notes: comments explicitly justify keeping this separate from `UnsymbolizedFrames`; the same external-symbol-lookup caveats apply.
