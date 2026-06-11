# Research: sources/systemtap/initscript/99stap/start-staprun.sh

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/initscript/99stap/start-staprun.sh`
Purpose: initramfs-time launcher that loads configured SystemTap kernel modules through `staprun`. It reads `/etc/systemtap-params.conf`, writes temporary logs/PID-related files under `/run/systemtap`, expands per-script options via `eval`, and optionally redirects stderr per `LOG_BOOT_ERR`. Risks: unquoted variable expansions and `eval` mean config values must be trusted and shell-safe.
