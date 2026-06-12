# Research: sources/pkgconf/libpkgconf/fragment.c

## Purpose
`fragment.c` parses, stores, deduplicates, filters, copies, and renders compiler/linker argument fragments such as `-I`, `-L`, `-l`, framework flags, and unmergeable option groups.

## Important APIs/data structures
Key APIs are `pkgconf_fragment_parse`, `pkgconf_fragment_add`, `pkgconf_fragment_insert`, `pkgconf_fragment_copy`, `pkgconf_fragment_copy_list`, `pkgconf_fragment_filter`, `pkgconf_fragment_render_buf`, `pkgconf_fragment_delete`, `pkgconf_fragment_free`, and `pkgconf_fragment_has_system_dir`. `pkgconf_fragment_t` carries an embedded list node, type character, data string, child list, and flags.

## Control flow
Parsing uses `pkgconf_argv_split`, combines greedy flags like bare `-I` with their following argument, then calls `pkgconf_fragment_add`. Add evaluates variables, reparses unquoted variable expansions, injects sysroot when policy permits, and groups special fragments as children when flags such as `-framework` or `-Wl,--start-group` require paired ordering. Copying applies mergeback/deduplication rules before appending. Rendering shell-escapes unsafe spans, emits `-<type><data>`, then recursively renders children separated by the requested delimiter.

## Dependencies
The module depends on argv splitting, bytecode variable evaluation, path matching for system filters, buffer escaping, list helpers, and client flags controlling sysroot and merge policy.

## Integration points
`pkg.c` uses this module for `CFLAGS`, `LIBS`, private/shared variants, and final graph output collection. `output.c` or callers can render fragment lists to user-visible strings.

## Risks
Argument ordering is subtle because mergeback removes or repositions duplicates. Sysroot injection has compatibility branches for freedesktop/pkgconf 1.x behavior. Child fragments must be freed recursively; `pkgconf_fragment_delete` only frees one node and not children.

## Test/build signals
Regression tests should cover greedy flag parsing, quoted arguments, sysroot and already-sysrooted paths, uninstalled packages, framework/group children, duplicate `-l`/`-I`/`-L`, private merges, system include/library filtering, and render escaping.
