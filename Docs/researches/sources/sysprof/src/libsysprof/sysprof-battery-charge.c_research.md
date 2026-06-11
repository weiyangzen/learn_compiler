# Research: sources/sysprof/src/libsysprof/sysprof-battery-charge.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-battery-charge.c`
- Purpose: `SysprofInstrument` implementation that samples battery charge counters from Linux sysfs and records them into capture counters.
- Important symbols/config: scans `/sys/class/power_supply`, filters `type == Battery`, defines one combined counter plus per-battery counters, and polls every 0.5s using Dex async I/O.
- Dependencies/integration: depends on `SysprofRecording`, `SysprofCaptureWriter`, Dex futures/AIO, and Linux sysfs files like `charge_now`, `model_name`, `type`.
- Risks/study notes: Linux-only by behavior though not compile-gated here; assumes `charge_now` exists and values are µAh-like integers; if only the combined pseudo-counter would exist, recording is skipped to avoid empty UI rows.
