# Research: sources/lttng-tools/tests/regression/tools/regen-metadata/test_regenerate_rotate.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/regen-metadata/test_regenerate_rotate.py`
- Purpose: validates that rapid metadata regeneration plus session rotation does not corrupt archived metadata/traces.
- Important symbols: `test_regenerate_rotate_local_ust()`, `test_regenerate_rotate_local_kernel()`, `validate_paths()`, destructive-storage `setup()/teardown()`, and `check_requirements()`.
- Dependencies: sessiond, optional kernel tracer, many external tools (`truncate`, `losetup`, `mkfs.ext4`, `dmsetup`, `mount`, `umount`, `blockdev`), and `lttngtest.count_events()`.
- Integration role: reproduces race conditions by writing traces onto a delayed block device and validating rotated archives in batches.
- Risks: substantial system-side effects, root-only, destructive-test gated; storage setup is complex and failure-prone; `validate_paths()` deletes chunks after validation, so postmortem data depends on preservation logic.
- Study note: delaying writes is the core trick to widening the regenerate/rotate race window.
