# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_chrome_interactions.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_chrome_interactions.py`
Purpose: focused validation of page-load interaction metrics.

- `ChromeInteractions(TestSuite)` contains a single test over `chrome.page_loads`.
- Verifies navigation-level rows with `navigation_id`, start timestamp, FCP/LCP durations and timestamps, and `browser_upid`.
- Includes a case where `lcp`/`lcp_ts` are `NULL`, so absent milestones are part of expected behavior.
- Integration role: narrow golden for page-load milestone extraction.
- Risks: small suite footprint means less coverage breadth, but also easy detection of regressions in page-load view semantics.
- Study note: useful starter file for understanding the `chrome_page_loads` schema.
