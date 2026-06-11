# Research: sources/pkg-config/glib/glib/gthread.h

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthread.h`
Purpose: public threading API/ABI header defining thread, lock, condition, TLS, and once-initialization types plus the exported function and macro surface.

Important symbols/configuration:
- Public opaque-ish ABI carriers: `GMutex`, `GRWLock`, `GCond`, `GRecMutex`, `GPrivate`, `GOnce`, `GThread`.
- Convenience lock macros: `G_LOCK_DEFINE`, `G_LOCK`, `G_UNLOCK`, `G_TRYLOCK`, with debug-logging variants under `G_DEBUG_LOCKS`.
- One-time init macros: `G_ONCE_INIT`, `g_once()`, GNUC-enhanced `g_once_init_enter/leave` wrappers with static assertions.
- TLS init macro: `G_PRIVATE_INIT(notify)`.
- Exported APIs for thread creation, locking, condvars, TLS, once, and processor count.

Dependencies/integration:
- Depends on `gatomic.h` and `gerror.h`.
- The small opaque storage layouts here must match platform backend expectations in `gthread-posix.c` and `gthread-win32.c`.

Risks:
- ABI compatibility depends on these struct/union sizes and zero-init behavior staying aligned with backend assumptions.
- Macro/function name overloading for `g_once_init_enter/leave` is deliberate but can be tricky when debugging preprocessed output.
- `G_LOCK_*` macros use global-symbol name mangling; they are simple but create process-global locks, not scoped objects.

Study notes:
- This header is where the “statically zero-initialized locks are valid” contract is established.
- `GPrivate` exposes a `notify` hook in its layout; the backends use that to install TLS destructors lazily.
