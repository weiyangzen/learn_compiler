# Research: sources/mold/test/push-pop-state.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/push-pop-state.sh`
Purpose: tests `-push-state/-pop-state` scoping for `-as-needed` and `-static`. Important symbols/config: first executable should DT_NEEDED only `a.so`, not `b.so`; if static is supported, a nested `-static` state is shown to revert after pop. Dependencies/integration: stateful option stack handling. Risks/study notes: confirms CLI state does not leak across boundaries.
