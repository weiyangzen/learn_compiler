# Research: sources/sysprof/src/sysprofd/meson.build

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/meson.build`
- Purpose: build/install recipe for the privileged `sysprofd` daemon and its generated D-Bus interfaces.
- Important symbols/configuration: runs `gnome.gdbus_codegen()` for profiler/service/unwinder XML, builds `sysprofd` from daemon sources plus generated code, links GLib/GIO/GIO Unix/Polkit/libsysprof-capture, installs as PIE into `pkglibexecdir`.
- Dependencies/integration: also configures D-Bus service file, D-Bus bus policy, systemd unit, Polkit policy, and installs selected interface XML into `dbus-1/interfaces`.
- Risks/study notes: `install_data()` includes `Profiler.xml` and `Service.xml` but not `Unwinder.xml`, which is a packaging/API visibility gap if clients expect the unwinder introspection file to be installed.
