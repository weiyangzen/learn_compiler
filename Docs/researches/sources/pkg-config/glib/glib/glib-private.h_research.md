# Research: sources/pkg-config/glib/glib/glib-private.h

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/glib-private.h`
- Purpose: Internal header declaring private shared GLib APIs and the `GLibPrivateVTable` layout.
- Important symbols: direct internal function declarations (`g_get_worker_context`, `g_check_setuid`, `g_dir_open_with_errno`, etc.), `GLIB_PRIVATE_CALL(symbol)` macro, and `GLibPrivateVTable`.
- Dependencies/config: Includes public `<glib.h>` plus internal `gwakeup.h`; Win32-only private path helpers are declared here too.
- Integration role: Defines the contract consumed through `glib__private__()` by sibling libraries.
- Risks: Comment/footer mismatch (`__G_MAIN_H__` vs actual file) suggests copy-paste maintenance debt. Any vtable field addition/reordering is private-ABI fragile.
- Study notes: The table intentionally groups related internals by subsystem (`gwakeup`, `gmain`, directory helpers).
