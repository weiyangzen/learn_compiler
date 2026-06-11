# Research: sources/perfetto/test/cts/perfetto_device_preparer.sh

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/perfetto_device_preparer.sh`
Purpose: pre/post test device-state fixer for automotive devices. Important logic: accepts only `setup|teardown`, no-ops on non-automotive builds, saves/restores `persist.traced.enable` through `/data/local/tests/persist.traced.enable.saved`. Dependencies: `getprop`, `setprop`, shell/file permissions. Integration role: ensures tracing is enabled temporarily where platform defaults differ. Risk/study note: typo in comment (`tead-down`) is harmless; the script intentionally mutates global device state.
