# Research: sources/uclibc-ng/libc/misc/internals/tempname.h

## Purpose
`tempname.h` declares the internal temporary-name helper APIs and creation-kind constants.

## Important APIs/Data Structures
- `___path_search(char *tmpl, size_t tmpl_len, const char *dir, const char *pfx)` is declared hidden.
- `__path_search(tmpl, tmpl_len, dir, pfx, try_tmpdir)` is macro-mapped to `___path_search`, ignoring the disabled `try_tmpdir` parameter.
- `__gen_tempname(char *__tmpl, int __kind, int flags, int suffixlen, mode_t mode)` is declared hidden.
- Creation constants are `__GT_FILE`, `__GT_BIGFILE`, `__GT_DIR`, `and __GT_NOCREATE`.

## Control Flow
This header contributes declarations and macros only. Consumers include it, call `__path_search` or `__gen_tempname`, and the compiled implementation in `tempname.c` supplies the behavior.

## Dependencies
- `<stddef.h>` for `size_t` through `__need_size_t`.
- `<sys/types.h>` for `mode_t`.
- The listed `tempname.c` implementation.
- Internal symbol visibility attributes.

## Integration Points
- Provides a stable internal contract for temporary-file wrappers elsewhere in libc.
- Documents that `$TMPDIR` support is disabled through the macro signature adaptation.
- Keeps kind values shared between callers and implementation.

## Risks
- The macro discards `try_tmpdir`; callers expecting environment lookup will not get it.
- Kind constants must match the switch in `tempname.c`.
- Changing declarations affects hidden internal ABI across libc objects.

## Test/Build Signals
- Compilation should see matching prototypes for `tempname.c`.
- Tests of callers should confirm the ignored `try_tmpdir` parameter does not change behavior.
- Static analysis should find no mismatch between `__GT_*` values and implementation cases.
