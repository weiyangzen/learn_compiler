# Research: sources/mold/third-party/zstd/lib/compress/hist.h

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/compress/hist.h`
Purpose: public/internal header declaring histogram APIs and workspace requirements.

Important symbols/configuration:
- API declarations:
  - `HIST_count()`
  - `HIST_isError()`
  - `HIST_count_wksp()`
  - `HIST_countFast()`
  - `HIST_countFast_wksp()`
  - `HIST_count_simple()`
  - `HIST_add()`
- Workspace constants:
  - `HIST_WKSP_SIZE_U32 1024`
  - `HIST_WKSP_SIZE` in bytes
- Includes `../common/zstd_deps.h` for `size_t`.

Dependencies:
- Only `zstd_deps.h` directly; implementation details live in `hist.c`.

Integration role:
- Defines the contract other compression modules consume when collecting frequency stats.
- Documents which variants are safe vs unsafe and the required workspace sizing.

Risks:
- Safety caveats are API-level, not enforced by the type system.
- The header’s comments are important for correct use of the “Fast” and `_wksp` variants.

Study notes:
- Useful as the concise contract summary before reading `hist.c`.
- Note that “unsafe” here specifically means out-of-range byte values relative to the caller-provided symbol bound.
