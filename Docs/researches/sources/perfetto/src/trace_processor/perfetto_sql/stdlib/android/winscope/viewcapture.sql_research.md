# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/viewcapture.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/viewcapture.sql`
Purpose: exposes Android `android.viewcapture` snapshots and per-view nodes. Important symbols: `android_viewcapture` and `android_viewcapture_view`; view rows include `node_id`, `hashcode`, visibility, parent linkage, class/view ids, and `trace_rect_id`. Dependencies: `__intrinsic_viewcapture` and `__intrinsic_viewcapture_view`. Integration role: enables structural and geometric inspection of captured Android view hierarchies. Risks/study notes: rect interpretation depends on the Winscope rect module; visibility is described as computed upstream, not derived here.
