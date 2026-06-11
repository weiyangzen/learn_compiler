# Research: sources/systemtap/privilege.cxx

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/privilege.cxx`
- Purpose: computes and names the current user’s SystemTap privilege level from UID/group membership.
- Important symbols: `pr_name()`, `pr_contains()`, `get_privilege_credentials()`, static cache `stp_privilege`.
- Dependencies: `unistd.h`/`sys/types.h` for `getuid/getegid/getgroups`, `staputil.h` for `get_gid()` and translated output, `privilege.h` for privilege bit definitions.
- Integration role: central runtime authorization helper; parser code also consults privilege state for gated operators and embedded code.
- Risks: cached result is process-global and never refreshed after first call; behavior assumes group names `stapdev`, `stapsys`, `stapusr` exist and encode hierarchy; error path only reports inability to read groups, then falls back to whatever partial privilege was set.
- Study notes: privilege inheritance is hierarchical by OR-ing broader sets when higher groups are present (`stapdev` implies `stapsys` and `stapusr`).
