# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/WorkQueue.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/WorkQueue.h`
- Purpose: blocking thread-safe work queue plus a `BufferWorkQueue` wrapper that tracks buffered byte count.
- Important symbols/deps: `push()`, `pop()`, `setMaxSize()`, `finish()`, `waitUntilFinished()`; `BufferWorkQueue::size()` waits for `finish()` then reports total queued bytes.
- Risks/study notes: `finish()` is symmetric for producers and consumers, so once called, later `push()`s fail and later `pop()`s drain to empty. Bounded queue behavior is central to pzstd’s memory throttling when serial decompression fallback is triggered.
