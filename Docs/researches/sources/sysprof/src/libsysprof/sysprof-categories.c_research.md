# Research: sources/sysprof/src/libsysprof/sysprof-categories.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-categories.c`
- Purpose: loads category rules from the compiled resource and matches symbol names by exact/prefix/suffix per binary nickname.
- Important symbols/config: `Rule` packs `kind`, `inherit`, and 5-bit category; parser treats `binary_nick:` lines as groups and rule lines as `match category [inherit]`.
- Dependencies/integration: calls `g_resources_lookup_data()` for `/org/gnome/libsysprof/categories.txt`, uses `line_reader`, and maps category nicknames via `GEnumClass`.
- Risks/study notes: parser assumes rules appear under a previously parsed group; malformed resource content can hit assertions via `sysprof_categories_add_rule()` if `binary_nick` was never set.
