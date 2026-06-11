# Research: sources/pkg-config/glib/glib/gbitlock.c

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbitlock.c`
- Implements tiny lock primitives that use one bit inside an integer or pointer-sized word as a contended lock: `g_bit_lock`, `g_bit_trylock`, `g_bit_unlock`, and pointer equivalents.
- Important symbols: futex helpers `g_futex_wait()`/`g_futex_wake()`, fallback `WaitAddress` list for emulated futexes, `g_bit_lock_contended[11]` contention classes, and `g_futex_int_address()` for mapping pointer locks onto a 32-bit futex word.
- Dependencies/config: selects Linux futex syscalls when `HAVE_FUTEX` is available, otherwise emulates with `GMutex`, `GCond`, `GSList`, `GSlice`; uses `gatomic.h`; x86/amd64 GCC may use inline `asm goto` `bts`/`btr` instructions.
- Integration role: lower-overhead synchronization primitive for GLib internals where embedding a full mutex is too expensive, especially in pointer-tagged/internal state words.
- Risks/study notes: locking two different bits in the same integer is explicitly unsupported and may deadlock; pointer locks are restricted to low 32 bits; futex emulation serializes through a global mutex/list; wakeups may be spurious, so callers rely on retry loops.
