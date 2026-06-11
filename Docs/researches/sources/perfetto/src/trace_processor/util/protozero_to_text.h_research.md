# Research: sources/perfetto/src/trace_processor/util/protozero_to_text.h

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/protozero_to_text.h`
- Purpose: public API for text-format-style protozero rendering.
- Important symbols: `NewLinesMode` toggles multiline versus space-separated output; `ProtozeroToText` overloads accept `ConstBytes` or `std::vector<uint8_t>`, with optional initial indent depth and unknown-field skipping.
- Dependencies: only exposes `DescriptorPool` and protozero byte view types.
- Integration role: lightweight wrapper for call sites that need human-readable proto inspection rather than structured JSON.
- Risks: overloads differ slightly in optional parameters (`initial_indent_depth` only on the `ConstBytes` overload), which can surprise callers if they switch representations.
- Study notes: default mode is multiline with unknown fields included.
