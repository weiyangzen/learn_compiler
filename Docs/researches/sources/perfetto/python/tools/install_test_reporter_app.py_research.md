# Research: sources/perfetto/python/tools/install_test_reporter_app.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/install_test_reporter_app.py`
Purpose: privileged installer for the CTS Perfetto reporter APK on a rooted/remounted Android device.

Important symbols/configuration: optionally downloads `CtsPerfettoReporterApp.apk`, parses package name and requested permissions from `aapt dump badging`, pushes a generated `privapp-permissions-<pkg>.xml`, stages the APK under `/system/priv-app`, restarts Android services, then installs it with `pm install -r -d -g -t`.

Dependencies/integration: relies on `aapt`, `adb root/remount`, and `perfetto_prebuilts.download_or_get_cached`.

Risks/study notes: invasive device mutation script; it assumes successful remount/root and manually waits for system services. There is a typo in `PERMSISION_REGEX`, though it is consistently referenced.
