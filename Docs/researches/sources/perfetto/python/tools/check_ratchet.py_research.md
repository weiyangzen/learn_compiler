# Research: sources/perfetto/python/tools/check_ratchet.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/check_ratchet.py`
Purpose: ratchet-style presubmit that prevents regressions in counts of discouraged patterns in UI TypeScript sources.

Important symbols/configuration: `Check` dataclass plus `CHECKS` for eslint `no-explicit-any` suppressions and `RUN_METRIC(` uses. `do_check()` scans all `.ts` files and fails if counts increase or, intentionally, if counts decrease until the expected constants are updated.

Dependencies/integration: tied to `ui/src` and intended for CI/presubmit use.

Risks/study notes: counts are regex-based and can be fooled by comments/strings. The script intentionally returns failure on improvement to force manual ratchet updates.
