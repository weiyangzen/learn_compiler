# Research: sources/perfetto/src/protozero/filtering/message_filter.h

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter.h`
- Purpose: declares the runtime message filter and its configuration, input/output wrappers, field-usage tracking, and nested stack state.
- Important symbols: nested `Config`, `InputSlice`, `FilteredMessage`, `LoadFilterBytecode`, `SetFilterRoot`, `FilterMessageFragments`, `enable_field_usage_tracking`, `string_filter()`, and private `StackState`.
- Configuration surface: bytecode plus optional overlay, adjustable logical root path, mutable `StringFilter` rule set.
- Internal design: `StackState` tracks per-message byte limits, bytes-to-skip for current len-delimited payload, output backfill metadata for nested lengths, current filter message index, optional string-filter payload pointer, and action (`kDrop`, `kPassthrough`, `kFilterString`).
- Integration role: consumer-facing runtime API layered over parser/tokenizer/string filter.
- Risks: `field_usage_` keys are binary varint paths, not human-readable strings; callers inspecting them should use `FilterUtil::LookupField`. `FilteredMessage::size` is used length, not capacity.
- Study notes: comments explain why length backfilling uses redundant varints and why the first stack entry is a sentinel for fast-path simplification.
