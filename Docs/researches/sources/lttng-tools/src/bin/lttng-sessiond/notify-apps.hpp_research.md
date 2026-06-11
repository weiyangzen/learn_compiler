# Research: sources/lttng-tools/src/bin/lttng-sessiond/notify-apps.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notify-apps.hpp`

Purpose: small build-conditional interface for launching the application notification thread.

Important symbols/configuration:
- `launch_application_notification_thread(int apps_cmd_notify_pipe_read_fd)`.
- Stub inline version under `#else` when `HAVE_LIBLTTNG_UST_CTL` is absent, returning `true`.

Dependencies:
- Build-time `HAVE_LIBLTTNG_UST_CTL`.

Integration role:
- Lets the rest of sessiond call a uniform launcher regardless of UST control support.

Risks:
- Stubbed success can hide that no notification thread exists on builds without UST support; callers must rely on feature gating elsewhere.

Study notes:
- Pure compatibility header; most behavior is in the `.cpp`.
