# Research: sources/perfetto/src/base/logging.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/logging.cc`
- Purpose: runtime log formatting, callback dispatch, stderr/logcat emission, optional crash-log ring buffer serialization.
- Important symbols: global callback `g_log_callback`, `LogMessage`, `SetLogMessageCallback`, optional `MaybeSerializeLastLogsForCrashReporting`, ANSI color constants.
- Dependencies: build flags, time, crash keys, `StringView`, string utils, `LogRingBuffer`, Android abort-message API, optional debug-crash constructor hook.
- Integration role: base logging backend for the repository; also packages pre-crash context by combining crash keys and recent logs.
- Risks: callback path bypasses default printing/ring-buffer append entirely; formatting uses dynamic growth up to 128 KiB; crash serialization is intentionally racy if multiple threads fatal concurrently.
- Study notes: filename/line column is fixed-width with left truncation; color output is disabled on Windows/WASM/Chromium builds.
