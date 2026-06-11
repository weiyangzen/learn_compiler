# Research: sources/mold/third-party/mimalloc/src/options.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/options.c`
Purpose: central runtime option table, early logging pipeline, and error/reporting infrastructure for mimalloc.

- `options[]` is the authoritative option descriptor table: default value, init state, enum index, current name, and optional legacy env name. Defaults are heavily compile-time configurable via `MI_DEFAULT_*`.
- `mi_option_init` lazily initializes each option from environment variables prefixed with `mimalloc_`, supports legacy names, boolean text values, and numeric size suffixes (`K/M/G/T`, normalized to KiB for some options).
- `_mi_options_init` eagerly initializes all options at process load, sets message limits, resolves guarded-mode incompatibility with large OS pages, and optionally prints config when verbose.
- Access API is split between `_mi_option_get_fast` and public helpers like `mi_option_get`, `mi_option_get_clamp`, `mi_option_get_size`, `mi_option_set`, and enable/disable wrappers.
- Output handling is staged: before user registration, messages accumulate in `out_buf`; after process load, `mi_add_stderr_output` mirrors to stderr; `mi_register_output` replaces the sink and flushes buffered output.
- Reentrancy protection for logging is via thread-local `recurse` plus `_mi_preloading()` checks on Apple/TLS-guarded builds; this is critical because allocator diagnostics can happen while malloc redirection is active.
- Error/warning emission is rate-limited with atomic `error_count`/`warning_count`, and `_mi_error_message` additionally invokes a registered error handler or default abort policy depending on `MI_DEBUG`, `MI_SECURE`, and `MI_XMALLOC`.
- Dependencies include the local libc shims (`_mi_str*`, `_mi_vsnprintf`), atomic helpers, primitive stderr/env hooks, thread-id helpers, and compile-time feature macros.
- Risk: option descriptors are intentionally racy during first initialization across threads; comments say this is acceptable because the same value should converge, but it is still non-serialized state mutation.
- Risk: invalid env parsing uses `strstr("1;TRUE;YES;ON", buf)`-style membership checks, which assumes exact uppercase tokens produced by prior normalization; it is simple but not a token parser.
- Study note: this file is the best entry point for understanding runtime tunables, diagnostics, and early-boot constraints.
