# Research: sources/perfetto/src/trace_processor/util/streaming_line_reader.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/streaming_line_reader.cc`
Purpose: implementation of a chunk-friendly line tokenizer for large streamed text inputs.

Important symbols/configuration: `BeginWrite` reserves writable space in `buf_`; `EndWrite` shrinks to actual write size, tokenizes complete newline-terminated lines, then erases consumed bytes while retaining any trailing partial line. `Tokenize` scans for `'\n'`, batches `base::StringView`s, and invokes `lines_callback_`.

Dependencies/integration: relies on `perfetto/base/logging.h` DCHECKs and `base::StringView`. Designed for streaming decompression pipelines.

Risks/study notes: only newline-terminated lines are emitted; a trailing unterminated fragment remains buffered forever unless more data arrives. `erase` on `std::vector<char>` is O(n), so repeated tiny writes with long carried-over tails can be costly.
