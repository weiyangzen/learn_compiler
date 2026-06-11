# Research: sources/perfetto/src/traced/probes/ftrace/printk_formats_parser.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/printk_formats_parser.cc`
Purpose: parses tracefs `printk_formats` text into an address-to-string mapping for symbolizing trace strings. It accepts duplicate lines, ignores malformed/empty-name entries, strips `:`/space/quotes, and stores only non-zero hex addresses.

Important symbols/configuration: `ParsePrintkFormats` uses `base::StringSplitter`, `StripPrefix/StripSuffix`, and `StringToUInt64(raw_address, 16)`. Integration role: feeds `ProtoTranslationTable` so runtime decoders can resolve kernel trace string addresses. Risk/study note: parsing is deliberately permissive and line-oriented, not schema-driven.
