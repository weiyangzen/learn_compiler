# Research: sources/pkg-config/glib/glib/ghook.h

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghook.h`
Defines the public hook data structures, flags, macros, callback typedefs, and function declarations. `GHookList` and `GHook` are not opaque, so field layout (`hook_id`, `flags`, `destroy`, bitfields in `GHookList`) is ABI relevant; macros like `G_HOOK_IS_VALID` and `g_hook_append` encode core semantics in headers. Integration role is direct embedding/extensibility support for subsystems wanting ordered callback lists. Risks/study notes: because structs are exposed, consumers can misuse invariants; the API relies heavily on callers respecting unlink/refcount rules rather than compile-time enforcement.
