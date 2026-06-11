# Research: sources/pkg-config/glib/glib/deprecated/gmain.h

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/deprecated/gmain.h`
- Purpose: compatibility header mapping obsolete main-loop names to current `g_main_loop_*` / `g_main_context_*` APIs.
- Important symbols: macro aliases such as `g_main_new`, `g_main_run`, `g_main_iteration`, `g_main_pending`, `g_main_set_poll_func`.
- Dependencies: wraps `<glib/gmain.h>` and relies entirely on modern GLib main-loop types/functions.
- Integration role: source-compatibility shim only; no new runtime implementation.
- Risks: macro aliases can hide type/signature mismatches and complicate debugging; typoed deprecation docs (`Deprected`) show low-maintenance status.
- Study notes: every alias targets the default main context (`NULL`) where relevant, preserving old semantics.
