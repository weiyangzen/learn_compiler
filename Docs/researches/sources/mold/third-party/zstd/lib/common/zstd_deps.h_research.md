# Research: sources/mold/third-party/zstd/lib/common/zstd_deps.h

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/common/zstd_deps.h`
Purpose: portability layer that centralizes libc/compiler dependencies so zstd can be retargeted to reduced-libc or custom environments.

Important symbols/configuration:
- Base dependency macros: `ZSTD_memcpy`, `ZSTD_memmove`, `ZSTD_memset`, with GCC builtins preferred.
- Feature-gated sections controlled by `ZSTD_DEPS_NEED_*`:
  - `MALLOC`: `ZSTD_malloc`, `ZSTD_calloc`, `ZSTD_free`
  - `MATH64`: `ZSTD_div64`
  - `ASSERT`: `assert()`
  - `IO`: `ZSTD_DEBUG_PRINT`
  - `STDINT`: `intptr_t` support
- `_GNU_SOURCE` is conditionally forced on Linux-like targets before standard headers, specifically to preserve downstream availability of `qsort_r()` when sources are combined.

Dependencies:
- Standard headers only: `limits.h`, `stddef.h`, `string.h`, plus optional `stdlib.h`, `assert.h`, `stdio.h`, `stdint.h`.

Integration role:
- Shared low-level contract used across common/compress code.
- Lets the third-party zstd copy compile in different environments without touching algorithmic code.

Risks:
- `_GNU_SOURCE` alters libc feature exposure globally in amalgamated builds; that can subtly affect unrelated code in a unified TU.
- Builtin-vs-libc selection may affect sanitizer visibility or unusual toolchains.
- Consumers replacing this header must preserve semantics, alignment expectations, and side effects.

Study notes:
- This file is infrastructure, not algorithmic logic, but it strongly shapes portability and build behavior.
- The `ZSTD_DEPS_NEED_*` pattern is worth following upward when analyzing why a TU includes specific libc features.
