# Research: sources/valgrind/coregrind/m_redir.c

## Purpose

`m_redir.c` maintains Valgrind's function redirection and wrapping state. It harvests redirect specifications from specially named symbols, matches them against loaded DebugInfo symbol tables, stores currently active address-to-address bindings, invalidates translations when bindings change, handles DebugInfo unloads, and answers translation-time lookup queries.

## Important APIs/data structures

- `Spec` represents a redirect specification: source soname pattern, function-name pattern, destination address, wrap/replace mode, global-only flag, behavioural equivalence class tag/priority, optional mandatory-failure messages, and transient match flags.
- `TopSpec` links a `DebugInfo` object to the list of specs harvested from it. A `NULL` `seginfo` represents hardwired startup specs.
- `Active` represents a live binding from original function address to replacement/wrapper address, including parent spec/symbol owners, behavioural equivalence data, wrap flag, and IFUNC flag. `from_addr` is first for OSet fast-key lookup.
- `activeSet` is an OSet keyed by `Active.from_addr`.
- `VG_(redir_initialise)` creates `activeSet` and installs platform-specific hardwired specs/actives.
- `VG_(redir_notify_new_DebugInfo)` scans a new object, extracts new specs, cross-matches new/existing specs and symbols, adds actives, and checks required text symbols.
- `VG_(redir_notify_delete_DebugInfo)` removes actives and specs associated with an unloaded object.
- `VG_(redir_do_lookup)` maps an original address to its redirection target or returns the original address.
- `VG_(redir_add_ifunc_target)` adds a concrete target binding for a resolved indirect function.
- `VG_(is_soname_ld_so)` identifies platform dynamic linker sonames.

## Control flow

Initialization asserts no `DebugInfo` objects exist yet, creates the active OSet, and adds platform-specific hardwired redirections for dynamic linker functions or amd64 Linux vsyscalls. These specs become active only when later DebugInfo loads provide matching symbols, while hardwired actives are inserted immediately.

On new DebugInfo notification, the module may force libc/pthread debuginfo loading, skips outer-Valgrind preload files when running inner Valgrind, scans text symbols, and uses `VG_(maybe_Z_demangle)` to identify redirection spec symbols. It applies soname synonyms, creates `Spec` nodes in `VG_AR_DINFO`, then computes incremental cross-products: new specs against existing symbols, existing specs against new symbols, and new specs against new symbols. `generate_and_add_actives` first marks specs whose soname pattern matches the object, scans text/global/IFUNC symbols and all aliases, matches function-name patterns, and calls `maybe_add_active`.

`maybe_add_active` validates the source address, detects duplicate/conflicting bindings, resolves conflicts only when nonzero behavioural equivalence tags match and priority selects a winner, inserts a copied `Active` node into the OSet, and discards translations at both source and destination addresses. Delete notification marks the departing `TopSpec`, collects active addresses to remove in a temporary word OSet, invalidates translations for removed bindings, frees spec strings/nodes, unlinks the `TopSpec`, and leaves hardwired entries alone.

Lookup is intentionally small: OSet lookup by original address; if missing, return original. If present, set `isWrap` for wrappers or IFUNC wrappers. IFUNC bindings return the load-notified `iFuncWrapper`; ordinary bindings return `to_addr`.

## Dependencies

The module depends on debuginfo symbol APIs, OSet, malloc/free arenas, options, sequence matching, trampoline/translation invalidation, tool interface data, machine function-entry conversion, address-space segment lookup, XArray, client state, demangling, process library directory, and platform config macros. It allocates redirect metadata in `VG_AR_DINFO` via local `dinfo_zalloc`, `dinfo_free`, and `dinfo_strdup`.

## Integration points

- `m_debuginfo` calls new/delete DebugInfo notifications.
- `m_translate` calls `VG_(redir_do_lookup)` before translating code addresses.
- Tool preload objects export specially encoded redirect/wrap symbols that this module decodes into specs.
- `VG_(discard_translations)` keeps translation caches coherent when redirection state changes.
- Load-notifier symbols set `VG_(client_freeres_wrapper)` and the IFUNC wrapper address.
- `--soname-synonyms`, `--trace-redir`, `--require-text-symbol`, and simulation hints affect matching and diagnostics.

## Risks

- Redirection correctness depends on encoded symbol names, soname/function wildcard matching, and loaded DebugInfo completeness.
- Conflicting redirections are ignored unless behavioural equivalence tags prove compatibility; ordering and priority matter.
- Address plausibility uses readable/executable client segments and includes platform-specific exceptions, so unusual mappings can be rejected.
- Mandatory redirects abort startup when expected symbols are stripped or unavailable.
- IFUNC handling requires a load-notified wrapper symbol before lookup can safely return a wrapper target.
- DebugInfo mutation during symbol iteration has platform-specific mitigation only for FreeBSD.
- The file contains extensive platform conditionals; adding a platform requires hardwired dynamic-linker policy and soname recognition.

## Test/build signals

Build coverage must span platform branches in `VG_(redir_initialise)` and `VG_(is_soname_ld_so)`. Runtime tests should load objects with redirect symbols, verify ordinary replacement and wrapper lookup, trigger duplicate and priority conflict cases, exercise soname synonyms and global-only matching, unload DebugInfo and confirm bindings disappear, check mandatory redirect failure messages, validate IFUNC target addition, and use `--trace-redir`/`show_redir_state` output for inspection.
