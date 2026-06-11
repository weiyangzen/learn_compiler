# Research: sources/sysprof/src/libsysprof/sysprof-polkit.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-polkit.c`
Purpose: adapts polkit async APIs into libdex futures and authorizes a D-Bus peer against a named policy. Important symbols/config: `_sysprof_polkit_authority()`, `_sysprof_polkit_check()`, `Authorize` payload, `authorize_fiber()`, and the callback pairs for authority acquisition and authorization result. Dependencies: PolkitAuthority/Subject/Details, GDBus unique names, libdex promises/scheduler. Integration: lets sysprof prove the current bus client is allowed before privileged operations proceed. Risks/study notes: subject identity is tied to the current D-Bus unique name; failed authorization becomes a generic `G_DBUS_ERROR_AUTH_FAILED` message rather than preserving richer polkit state.
