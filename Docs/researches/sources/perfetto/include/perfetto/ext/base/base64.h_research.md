# Research: sources/perfetto/include/perfetto/ext/base/base64.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/base64.h`
- Declares size helpers and encode/decode APIs for Base64 over raw buffers and `StringView`, returning lengths or `std::optional<std::string>` for decoded data.
- Integration is simple utility code with no build special cases. Study note: caller-managed buffer variants do not null-terminate and return `-1` on failure.
