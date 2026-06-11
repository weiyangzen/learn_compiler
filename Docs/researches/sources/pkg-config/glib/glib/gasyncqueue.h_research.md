# Research: sources/pkg-config/glib/glib/gasyncqueue.h

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/gasyncqueue.h`
- Purpose: public API for `GAsyncQueue`.
- Important symbols: opaque `GAsyncQueue`, lock/unlock APIs, ref/unref, push/pop/timeout/sort operations, deprecated unlocked-ref and `GTimeVal`-based timed pop variants.
- Dependencies: `glib/gthread.h` for `GMutex`, `GDestroyNotify`, `GCompareDataFunc`, `GTimeVal`.
- Integration role: public contract for the implementation in `gasyncqueue.c`; exposes both normal and `_unlocked` variants for batching operations under manual lock.
- Risks: API split between locked and unlocked variants requires strict caller discipline to avoid deadlocks; deprecated timed-pop APIs preserve legacy time representation.
- Study notes: `g_async_queue_new_full()` is the only constructor carrying item cleanup semantics.
