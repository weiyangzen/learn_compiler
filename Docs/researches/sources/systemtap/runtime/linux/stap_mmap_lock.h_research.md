# Research: sources/systemtap/runtime/linux/stap_mmap_lock.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stap_mmap_lock.h`
- Tiny compatibility shim for the `mmap_lock` API rename introduced around Linux 5.8.
- If `STAPCONF_MMAP_LOCK` is absent, it aliases `mmap_read_lock/trylock/unlock` to older `mm->mmap_sem` operations.
- Integration role: lets higher-level VMA walkers use the new naming regardless of kernel version.
- Study note: write locking is not wrapped here; only read-side helpers are provided.
