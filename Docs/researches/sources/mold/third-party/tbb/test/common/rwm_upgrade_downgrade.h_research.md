# Research: sources/mold/third-party/tbb/test/common/rwm_upgrade_downgrade.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/rwm_upgrade_downgrade.h`
Concurrency test scaffold for reader-writer mutex upgrade/downgrade semantics. Global atomic `Count` is incremented inside `Hammer<RWMutex>`, which acquires a read lock, attempts `upgrade_to_writer`, mutates `Count`, then `downgrade_to_reader`; `test_rwm_upgrade_downgrade` runs this across `utils::MinThread..MaxThread`. Dependencies are `test.h`, `utils.h`, and an RW mutex type with TBB-like `scoped_lock`; risk is test fragility if mutex implementations differ in upgrade semantics or starvation behavior.
