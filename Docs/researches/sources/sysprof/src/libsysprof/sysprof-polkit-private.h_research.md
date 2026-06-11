# Research: sources/sysprof/src/libsysprof/sysprof-polkit-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-polkit-private.h`
Purpose: declares the internal async polkit authorization helper. Important symbols: `_sysprof_polkit_authorize(connection, policy, details, allow_user_interaction)`. Dependencies: GIO D-Bus, libdex, polkit. Integration: shared privilege-acquisition primitive for instruments/recording when sysprofd or system services need authorization. Study note: the API is future-based rather than callback-based.
