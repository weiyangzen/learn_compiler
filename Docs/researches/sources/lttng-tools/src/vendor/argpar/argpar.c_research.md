# Research: sources/lttng-tools/src/vendor/argpar/argpar.c

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/argpar/argpar.c`
Purpose: C implementation of a small iterator-based command-line parser. It turns `argv` entries into heap-allocated item objects (`option` or `non-option`) and reports structured parse errors.

Important symbols/configuration:
- `ARGPAR_HIDDEN` hides symbols when vendored into shared libraries on non-Windows platforms.
- `argpar_iter` stores immutable user inputs (`argc`, `argv`, descriptors) plus parser state: current index `i`, `non_opt_index`, short-option group cursor `short_opt_group_ch`, and reusable `tmp_buf` for long-option name extraction.
- Item/error constructors: `create_opt_item`, `create_non_opt_item`, `set_error`.
- Core parsing helpers: `find_descr`, `parse_short_opt_group`, `parse_long_opt`, `parse_orig_arg_opt`.
- Public API implementation: `argpar_iter_create/destroy`, `argpar_iter_next`, `argpar_iter_ingested_orig_args`, item/error accessors and destructors.

Dependencies:
- Standard C memory/string/assert facilities.
- Public ABI/types from `argpar.h`.
- Uses `strdup`, so portability depends on libc support or equivalent declaration environment.

Integration role:
- This is the actual parser engine behind the public C API and, indirectly, the C++ wrapper.
- Descriptor lookup is linear over the sentinel-terminated descriptor array, preserving duplicate descriptors by returning the first match.
- Parsing preserves original argument order and distinguishes consumed `argv` count from emitted item count.

Risks:
- `argpar_iter_next()` treats `"--"` as a non-option item, not as an end-of-options marker; callers must not assume POSIX `getopt` semantics.
- `parse_long_opt()` grows `tmp_buf` by doubling `size`; if initial size assumptions ever change to zero, growth logic would break.
- API is allocation-heavy: each emitted item and each error object is heap-allocated.
- Missing-argument behavior differs slightly between short and long options: empty attached short arg (`-o`) is rejected when attached form is used, while `-o ''` via separate argv is accepted.

Study notes:
- The short-option group state machine is the key behavior to understand: grouped flags are emitted one at a time across repeated `argpar_iter_next()` calls.
- `orig_index` on errors is assigned in `argpar_iter_next()` after helper failure, not inside helper routines.
- Non-option items borrow `argv` strings; option items copy their argument strings.
