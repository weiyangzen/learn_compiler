# Research: sources/lttng-tools/src/bin/lttng-sessiond/register.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/register.hpp`

Purpose: declaration of the UST application registration thread launcher.

Important symbols/configuration:
- `launch_application_registration_thread(struct ust_cmd_queue *cmd_queue)`.

Dependencies:
- `lttng-sessiond.hpp` for `ust_cmd_queue` and thread types.

Integration role:
- Minimal interface used during sessiond startup.

Risks:
- None in the header itself; all behavior is in the implementation.

Study notes:
- This API returns an owning `lttng_thread *`, unlike `notify-apps.hpp`’s boolean launcher.
