# Research: sources/perfetto/ui/src/frontend/task_status.scss

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/task_status.scss`
- Purpose: styling for the status-bar task activity indicator and popup list.
- Key symbols/config: `.pf-task-status`, `__count`, `__list`, `__item`, `__elapsed`; compact font and tabular numerics.
- Dependencies/integration: used by `TaskStatus` plus theme variables.
- Risks/study notes: fixed width `42px` constrains large task counts.
