# Research: sources/sysprof/src/sysprof/sysprof-power-profiles.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-power-profiles.c`
Purpose: build a `GtkStringList` of available power profiles, querying UPower over D-Bus with a fallback static list. Important symbols: synchronous `g_dbus_connection_call_sync()` on `org.freedesktop.UPower.PowerProfiles` property `"Profiles"`; always prepends empty string for “No Change”; fallback order is `""`, `power-saver`, `performance`, `balanced`. Dependencies: GIO D-Bus, GTK string list. Integration role: powers the greeter’s power-profile combo row. Risks/study notes: synchronous system-bus call on UI path may stall startup; order from D-Bus is accepted as returned.
