# Research: sources/lttng-tools/src/vendor/fmt/os.cc

Source group: `group-007342-8318c2ad0190`
Grouped report: `Docs/researches/groups/group-007342-8318c2ad0190_research.md`

## `sources/lttng-tools/src/vendor/fmt/os.cc`
- Implements optional OS-facing functionality declared in `os.h`: Windows system-error text conversion, file/descriptor wrappers, pipes, page-size lookup, and buffered file output.
- Platform split is explicit. Windows-specific code defines `detail::system_message`, `utf8_system_category`, `system_category()`, `vwindows_error`, `format_windows_error`, and `report_windows_error`. Non-Windows/portable POSIX paths use `open`, `close`, `read`, `write`, `dup`, `dup2`, `fstat`, `pipe`, `sysconf`, and retry wrappers.
- Important helper config and types: local `rwresult` and `convert_rwcount()` normalize `read`/`write` argument types; `FMT_USE_FCNTL`, `FMT_POSIX_CALL`, `FMT_SYSTEM`, `FMT_RETRY`, and `FMT_RETRY_VAL` control syscall selection and EINTR retry behavior from the header.
- `buffered_file` wraps `FILE*` lifetime with RAII, throwing `fmt::system_error` on open/close/descriptor failures and using `report_system_error` in the destructor path.
- `file` is the lower-level FD wrapper. It owns `fd_`, exposes `size/read/write/dup/dup2/fdopen`, and contains the Windows wide-path open path via `utf8_to_utf16` and `_wsopen_s`. `pipe` composes two `file` instances. `detail::file_buffer` and `ostream` build buffered output on top.
- Integration role: depends on `format.h` for exception helpers, UTF conversion, buffer/appender machinery, and formatting error messages; provides the implementation backing the public APIs in `os.h`.
- ABI/binary relevance: object layout of `buffered_file`, `file`, `pipe`, `detail::file_buffer`, and `ostream` is fixed by this implementation. System-call wrapper macros make this code testable/substitutable and can materially change linkage behavior.
- Risks: destructor error reporting can only log, not recover; `file_buffer::~file_buffer()` calls `flush()` then `delete[]`, so failed writes at destruction time can surface late; Windows/non-Windows behavior diverges significantly; `dup2`/`close` intentionally do not retry on EINTR, which is correct but easy to misunderstand.
- Study notes: read this together with `os.h`. The key control flow is constructor/open -> RAII close/error reporting, plus `detail::file_buffer::grow`/`flush` for buffered output. Windows error formatting is a separate lane from generic `system_error(errno, ...)`.
