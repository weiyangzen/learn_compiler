# Research: sources/mold/third-party/zstd/lib/common/error_private.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/error_private.h`
- Purpose/role: private error-code utilities and return macros layered on public `zstd_errors.h`. Key pieces are `ERROR(name)`, `ERR_isError()`, `ERR_getErrorCode()`, `ERR_getErrorName()`, and the debug-aware control macros `RETURN_ERROR_IF`, `RETURN_ERROR`, and `FORWARD_IF_ERROR`.
- Risks/study notes: this header standardizes the internal convention that errors are negative `size_t` values cast from `ZSTD_ErrorCode`. Many internal functions rely on these macros for both control flow and optional debug logging, so understanding them simplifies reading the rest of the library.
