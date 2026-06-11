# Research: sources/pkg-config/glib/glib/gerror.c

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gerror.c`
- Purpose: implements the core `GError` allocation, copying, matching, propagation, clearing, and message-prefix helpers.
- Important symbols/config: `g_error_new[_literal|_valist]`, `g_set_error[_literal]`, `g_propagate_error`, `g_clear_error`, `g_prefix_error`, and `g_propagate_prefixed_error`; warnings use the shared `ERROR_OVERWRITTEN_WARNING` text when error pileups occur.
- Dependencies/integration: relies on `g_slice` for allocation and `gstrfuncs` for formatted string creation/concatenation. This is the central runtime used by modules like `gdir` and `gfileutils` for recoverable error reporting.
- Risks: pileup paths warn but do not free the newly created/propagated error, so misuse leaks memory; `g_error_new_valist()` only warns on invalid `domain`/`format` for compatibility, meaning bad legacy callers can proceed into undefined behavior.
- Study notes: semantics are intentionally simple: `GError` is just domain/code/message, and all higher-level discipline is enforced by convention plus runtime warnings rather than type safety.
