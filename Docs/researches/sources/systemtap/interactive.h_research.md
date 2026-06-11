# Research: sources/systemtap/interactive.h

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/interactive.h`
**Purpose:** Minimal declaration surface for interactive mode. **Important symbols:** `interactive_mode(systemtap_session&, std::vector<remote*>)`. **Dependencies/integration:** Pulls in `session.h` and `remote.h`, so callers provide a live session plus resolved remote targets. **Risks/study notes:** No local policy here; behavior is entirely in `interactive.cxx`.
