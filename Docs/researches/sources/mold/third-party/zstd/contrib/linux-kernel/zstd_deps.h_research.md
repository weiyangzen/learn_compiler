# Research: sources/mold/third-party/zstd/contrib/linux-kernel/zstd_deps.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_deps.h`
- Purpose: libc-substitution layer for building zstd inside the Linux kernel or other no-libc environments.
- Important symbols/deps: defines `ZSTD_memcpy/memmove/memset` via compiler builtins; optional blocks provide fail-only malloc hooks, `ZSTD_div64()`, `assert()` via `WARN_ON`, debug printing via `pr_debug`, and `intptr_t` support gating.
- Risks/study notes: allocation macros intentionally return `NULL`, forcing static/custom allocation paths. Behavior is controlled by upstream `ZSTD_DEPS_NEED_*` feature macros, so build configuration determines which compatibility pieces are active.
