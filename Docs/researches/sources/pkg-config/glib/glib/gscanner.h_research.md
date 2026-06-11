# Research: sources/pkg-config/glib/glib/gscanner.h

Source group: `group-007619-820d78f4108f`
Grouped report: `Docs/researches/groups/group-007619-820d78f4108f_research.md`

## `sources/pkg-config/glib/glib/gscanner.h`

Declares the public `GScanner` API and the ABI-visible data structures consumed by callers. It exposes token/error enums, the token-value union, the scanner configuration bitfield, the scanner state struct, creation/input/token APIs, scoped symbol APIs, and compatibility macros for deprecated pre-scope helpers.

Important symbols and configuration surface:
- Character-set macros (`G_CSET_A_2_Z`, `G_CSET_a_2_z`, `G_CSET_DIGITS`, `G_CSET_LATINC`, `G_CSET_LATINS`) are intended as building blocks for `GScannerConfig` identifier rules.
- `GErrorType` defines lexer error categories used through `GTokenValue.v_error`.
- `GTokenType` mixes literal punctuation tokens (`'('`, `')'`, etc.) with abstract tokens starting at `256` (`G_TOKEN_STRING`, `G_TOKEN_SYMBOL`, comments, errors). `G_TOKEN_LAST` marks the private upper bound.
- `GTokenValue` is the ABI union for semantic values; `store_int64` in config determines whether integer-like tokens should be read from `v_int64` rather than `v_int`.
- `GScannerConfig` is a compact, mutable runtime grammar definition. The bitfields show intended on-the-fly reconfiguration during scanning.
- `struct _GScanner` exposes both public and nominally private fields in the header, including token/lookahead state and internal storage like `symbol_table`, input pointers, and `scope_id`.

Dependencies and integration role:
- Depends on GLib core headers for `GData`, `GHashTable`, `GHFunc`, and export/annotation macros like `GLIB_AVAILABLE_IN_ALL`, `G_GNUC_PRINTF`, `G_BEGIN_DECLS`.
- Serves as the stable interface contract for embedders implementing parsers, config readers, or DSL tokenizers on top of GLib.

Risks and ABI/study notes:
- Because `GScanner` and `GScannerConfig` layouts are public, consumers may rely on fields directly; that increases ABI sensitivity even though some members are marked private in comments.
- Bitfields plus union usage mean callers must respect config-dependent interpretation of `GTokenValue`; reading `v_int` when `store_int64` is enabled is a correctness risk.
- Deprecated macros (`g_scanner_add_symbol`, `g_scanner_remove_symbol`, `g_scanner_foreach_symbol`, freeze/thaw no-ops) preserve source compatibility, so downstream code may still use old scope-0 conventions.
- The include guard enforces inclusion through `<glib.h>`, signaling this header is part of the broader GLib public API surface rather than standalone tooling.
