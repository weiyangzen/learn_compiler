# Research: sources/perfetto/python/tools/update_permalink.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/update_permalink.py`
Purpose: fetches an existing Perfetto UI permalink state blob, upgrades its serialized state schema stepwise, uploads the new blob to GCS, and prints a new UI URL.

Important symbols/configuration: `CURRENT_STATE_VERSION = 28`; upgrade functions mutate copied state dicts from versions 15 through 27; `bug_compatible_hash_mangling()` preserves historical object naming behavior; `upload_state()` stores JSON to `perfetto-ui-data`.

Dependencies/integration: uses unauthenticated HTTP/GCS access via `urllib`, JSON state blobs, and hard-coded UI/storage bucket conventions.

Risks/study notes: there are visible defects: `upgrade_20` is defined twice, so the first version is overwritten; `--target-version` is not typed as `int`, so a user-supplied value becomes a string and will break `range(old_state_version, new_state_version)`. SSL verification is explicitly disabled for fetch/post helpers.
