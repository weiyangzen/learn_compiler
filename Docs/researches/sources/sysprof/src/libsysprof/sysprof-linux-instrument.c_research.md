# Research: sources/sysprof/src/libsysprof/sysprof-linux-instrument.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-linux-instrument.c`
- Purpose: captures Linux process/mount/maps metadata into recordings, both at prepare time and when new processes start.
- Key symbols/configuration: required policy `"org.gnome.sysprof3.profile"`; `PROCESS_INFO_KEYS` asks for `pid,maps,mountinfo,cmdline,comm,cgroup`; `add_mmaps()` writes map frames; `populate_overlays()` infers Podman/Flatpak overlays from cgroup regexes; `add_process_info()` writes process records, mountinfo files, maps, and overlay metadata; `process_started` fetches `/proc/<pid>/mountinfo` and `/.flatpak-info` via sysprofd.
- Dependencies/integration: depends on `SysprofRecording`, capture writer APIs, `SysprofPodman`, maps parser, D-Bus service `org.gnome.Sysprof3`, helper fallback `helpers_get_process_info()`, and the instrument orchestration layer.
- Risks/study notes: `seen` is keyed only by PID, so PID reuse in long-lived sessions can suppress later process metadata; process-start filtering hardcodes service names to avoid feedback loops; container handling is heuristic and Fedora/Podman-centric per the in-code comment.
