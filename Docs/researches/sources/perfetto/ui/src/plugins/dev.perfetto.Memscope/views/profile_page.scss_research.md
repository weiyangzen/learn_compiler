# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/profile_page.scss

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/profile_page.scss`
Defines the specialized profile-recording bar and related source chips. Important selectors include `.pf-memscope-profile-bar*`, recording badge pulse, stopping variant, and source-chip styles. Integration role: used only by `profile_page.ts` when an in-session heap profile is active. Risk/study note: it redefines `@keyframes pf-memscope-pulse`, so naming collisions rely on identical intent rather than isolation.
