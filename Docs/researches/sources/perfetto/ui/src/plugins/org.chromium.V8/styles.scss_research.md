# Research: sources/perfetto/ui/src/plugins/org.chromium.V8/styles.scss

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.V8/styles.scss`
- Purpose: styling for V8 tab loading states, percent-bar cells, and split-pane source viewer layout.
- Important selectors: `.pf-v8-loading-container`, `.pf-v8-percent-cell`, `.pf-v8-source-view`, `.pf-script-list-pane`, `.pf-v8-source-script-details`.
- Integration role: supports the runtime-call-stats grid’s inline percentage bars and the source browser’s full-height split layout.
- Risk/study note: nested selectors assume specific child class names from tab components; layout coupling is fairly tight.
