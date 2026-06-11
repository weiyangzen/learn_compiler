# Research: sources/pkg-config/rpmvercmp.c

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/rpmvercmp.c`
- Purpose: version comparison routine borrowed from RPM, used to implement pkg-config’s version semantics.
- Important symbols: `rpmvercmp(const char *a, const char *b)`; helper macros `rstreq`, `risalnum`, `risdigit`, `risalpha`.
- Dependencies: GLib `g_alloca`, libc string/ctype, local `rpmvercmp.h`.
- Integration role: backend for `compare_versions()` and all `Requires`/CLI version constraint checks in `pkg.c` and `main.c`.
- Risks/study notes: algorithm compares alphanumeric segments with RPM semantics rather than strict dotted-number parsing; comments note intentional divergence only for C99 avoidance, so behavior is expected to track upstream RPM closely.
