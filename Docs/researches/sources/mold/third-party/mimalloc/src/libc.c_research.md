# Research: sources/mold/third-party/mimalloc/src/libc.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/libc.c`
Purpose: minimal libc replacement layer used very early in process lifetime, both to reduce libc linkage and to avoid allocator-recursion/CRT-init problems before `main` when mimalloc may already intercept allocation.

- Core string helpers are `_mi_toupper`, `_mi_strnicmp`, `_mi_strlcpy`, `_mi_strlcat`, `_mi_strlen`, `_mi_strnlen`; they are deliberately tiny and null-tolerant.
- `_mi_getenv` is a guarded wrapper around `_mi_prim_getenv`; with `MI_NO_GETENV` it hard-disables env lookup, otherwise it rejects tiny buffers (`result_size < 64`).
- The formatting layer is `_mi_vsnprintf`/`_mi_snprintf`, backed by `mi_outc`, `mi_outs`, `mi_out_fill`, `mi_out_alignright`, and `mi_out_num`.
- Supported format surface is intentionally narrow: signed/unsigned integers, hex/pointers, strings, width/fill/alignment, and limited length modifiers (`z`, `t`, `l`, `ll`, `L`). This is enough for allocator diagnostics without pulling in full libc `printf`.
- Integration role: `options.c`, `prim/unix/prim.c`, and message/error paths rely on these helpers for env parsing and logging without early-runtime hazards.
- Dependencies are only mimalloc headers plus `_mi_prim_getenv`; no direct libc formatting/environment APIs are used in the active path.
- Risk: `_mi_strnicmp` compares uppercased bytes during the loop but returns raw `*s - *t` on exit, so ordering is not fully case-insensitive; likely acceptable because callers use it as equality/prefix testing.
- Risk: `_mi_vsnprintf` silently drops non-printable characters and handles `INTMAX_MIN` conservatively (`x > INTMAX_MIN` before negation), so it is diagnostic-safe but not a general `snprintf` replacement.
- Study note: pointer formatting width logic is allocator-specific and attempts stable fixed-width hex output without libc.
