# Research: sources/sysprof/src/sysprof/sysprof-time-ruler.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-ruler.c`
Purpose: Custom-drawn timeline ruler showing tick labels over the session’s visible time span.
Important symbols/configuration: Property `session`; snapshot computes tick interval heuristically from visible duration, aligns ticks relative to document start, and draws labels plus vertical lines; `get_label_at_point()` maps an x-coordinate to formatted document-relative time.
Dependencies/integration: Reads selected/visible/document time spans from `SysprofSession`; redraws on `notify::selected-time` and `notify::visible-time`.
Risks/study notes: Tick-spacing heuristics are hand-tuned and include many thresholds; there is a typo-like duplicate `G_GNUC_BEGIN_IGNORE_DEPRECATIONS` with no matching begin/end symmetry in the visible snippet.
