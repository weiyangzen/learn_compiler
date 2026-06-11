# Research: sources/sysprof/src/sysprofd/sysprof3.service.in

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/sysprof3.service.in`
- Purpose: systemd unit template for the Sysprof daemon.
- Important symbols/configuration: `Type=dbus`, `BusName=org.gnome.Sysprof3`, `ExecStart=@sysprofdprivdir@/sysprofd`.
- Dependencies/integration: complements the D-Bus activation file and is installed by Meson into the system unit directory.
- Risks/study notes: no visible sandboxing, restart policy, or hardening options are configured here.
