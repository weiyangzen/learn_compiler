# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_scroll_jank.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_scroll_jank.py`
Purpose: comprehensive regression suite for Chrome scroll, input, graphics-pipeline, and jank-tagging stdlib modules.

- `ChromeScrollJankStdlib(TestSuite)` covers modules such as `chrome.scroll_jank.scroll_jank_v3`, `chrome.chrome_scrolls`, `chrome.scroll_jank.scroll_offsets`, `chrome.scroll_jank.predictor_error`, `chrome.input`, `chrome.graphics_pipeline`, `chrome.android_input`, `chrome.scroll_jank_v4`, and `chrome.scroll_jank_tagging`.
- Major coverage areas:
  - Janky frame identification and percentages.
  - Scroll interval extraction and scroll stats.
  - Input-to-frame lineage: coalesced inputs, touch-move to scroll-update mapping, update refs, browser/compositor/viz pipeline timing views.
  - Event-latency materialization with presentation-related timestamps and jank flags.
  - Android input reader/dispatcher enrichment when atrace categories are present.
  - v4 frame model and tag generation for janky frames.
- Dependencies: many version-specific trace files (`m128`, `m131`, `m132`, `m133beta`, `m144`) reflect evolving Chrome instrumentation schemas.
- Integration role: this is the primary compatibility net for Chrome scrolling and presentation analysis SQL, including multi-stage joins across browser, compositor, viz, GPU, and Android input subsystems.
- Risks: extremely brittle goldens with many timestamps, slice IDs, and version-conditioned semantics. Comments indicate intentional temporary dual coverage during Chrome rollouts.
- Study note: the file doubles as documentation of the layered data model: raw event latencies -> scroll update refs -> input pipeline -> frame pipeline -> frame info -> jank classification/tagging.
