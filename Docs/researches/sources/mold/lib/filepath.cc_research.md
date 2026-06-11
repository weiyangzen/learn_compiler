# Research: sources/mold/lib/filepath.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/filepath.cc`
- Purpose: platform-specific retrieval of the current executable path.
- Important symbols: `get_self_path`.
- Dependencies/integration: uses `/proc/self/exe` on most Unix, `sysctl` on FreeBSD; Apple/Windows currently hard-fail.
- Risks/study notes: platform support is intentionally incomplete here; callers must not expect success on macOS/Windows.
