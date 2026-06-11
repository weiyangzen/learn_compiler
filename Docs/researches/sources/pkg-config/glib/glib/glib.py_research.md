# Research: sources/pkg-config/glib/glib/glib.py

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/glib.py`
- **Purpose:** GDB helper script for GLib debugging: pretty-printers for `GList`, `GSList`, `GHashTable`, quark-to-string lookup, and a custom `gforeach` command.
- **Important symbols:** `read_global_var()`, `g_quark_to_string()`, printer classes (`GListNodePrinter`, `GSListNodePrinter`, `GListPrinter`, `GHashPrinter`), `pretty_printer_lookup()`, `register()`, `ForeachCommand`.
- **Dependencies/integration:** Uses the `gdb` Python API and assumes GLib internals/global symbols like `quarks`/`g_quarks`, `quark_seq_id`/`g_quark_seq_id`, and `g_str_hash` are visible in the debuggee. `register()` appends into `obj.pretty_printers`.
- **Risks:** Python 2-era code (`long()`, iterator `next()` methods) and symbol-name fallbacks make it version/tooling sensitive. `read_global_var()` can be shadowed by locals, as the file comments note.
- **Study notes:** `GHashPrinter` heuristically treats keys as strings if `hash_func == g_str_hash`; list printers intentionally avoid recursive node expansion by printing raw pointers.
