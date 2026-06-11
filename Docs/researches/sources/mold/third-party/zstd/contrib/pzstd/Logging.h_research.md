# Research: sources/mold/third-party/zstd/contrib/pzstd/Logging.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/Logging.h`
- Purpose: lightweight thread-safe logger with leveled printing and throttled progress updates.
- Important symbols/deps: log levels `kLogError..kLogVerbose`; `Logger::operator()` for plain logs, `update()` for rate-limited carriage-return progress, `clear()` to erase the progress line. Uses `std::mutex`, `FILE*`, and `std::chrono`.
- Risks/study notes: the file as shown uses `std::chrono` without including `<chrono>`, so it relies on transitive includes elsewhere. Progress output is terminal-style, not structured logging.
