# Research: sources/mold/third-party/zstd/tests/regression/result.h

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/result.h`
Purpose: defines the compact tagged-result type used throughout the regression harness.

- `result_error_t` distinguishes skip/system/compression/decompression/round-trip failures.
- `result_data_t` currently holds only `total_size`.
- `result_t` stores both error tag and payload; helper constructors/accessors are `static` inline-style functions in the header.
- Integration role: normalizes method outcomes so the runner can skip, print errors, or record compressed byte counts.
- Risks: callers must honor the comment and check `result_is_error()` before reading `result_get_data()`, because the type does not enforce validity.
- Study notes: header-defined helpers avoid a separate implementation unit for trivial constructors.
