# Research: sources/perfetto/src/trace_processor/util/streaming_line_reader.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/streaming_line_reader.h`
Purpose: public API and behavioral contract for `StreamingLineReader`.

Important symbols/configuration: `LinesCallback` receives `std::vector<base::StringView>`. API supports whole-buffer `Tokenize`, or incremental `BeginWrite`/`EndWrite`. Header documents two intentional differences vs `base::StringSplitter`: empty lines are preserved, and the last line is ignored unless newline-terminated.

Dependencies/integration: meant for use with `ZipReader`/compressed inputs, but usable generally for chunked text parsing.

Risks/study notes: callback `StringView`s are ephemeral and only valid during the callback. There is no flush/finalize API for emitting a final unterminated line.
