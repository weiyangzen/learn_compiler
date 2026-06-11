# Research: sources/lttng-tools/src/vendor/fmt/os.h

Source group: `group-007342-8318c2ad0190`
Grouped report: `Docs/researches/groups/group-007342-8318c2ad0190_research.md`

## `sources/lttng-tools/src/vendor/fmt/os.h`
- Public declaration layer for optional OS-specific `{fmt}` features: C-string wrapper views, Windows error helpers, RAII file/descriptor abstractions, pipes, buffered output streams, and `output_file(...)`.
- Important configuration surface: `FMT_USE_FCNTL` decides whether low-level file APIs are available; `FMT_POSIX`, `FMT_SYSTEM`, `FMT_POSIX_CALL`, `FMT_RETRY_VAL`, and `FMT_RETRY` abstract platform naming, syscall interception, and EINTR handling. These macros affect both behavior and testability.
- Key public symbols: `basic_cstring_view` (`cstring_view`, `wcstring_view`), `system_category`, `windows_error`/`report_windows_error` on Windows, `buffered_file`, `file`, `pipe`, `getpagesize`, `detail::buffer_size`, `detail::ostream_params`, `detail::file_buffer`, `ostream`, and `output_file`.
- `buffered_file` is a `FILE*` RAII wrapper with `print(...)` delegating into `fmt::vprint_buffered`/`fmt::vprint`. `file` is the descriptor-level wrapper with flag enum aliases (`RDONLY`, `WRONLY`, `RDWR`, `CREATE`, `APPEND`, `TRUNC`) that map through `FMT_POSIX(...)`.
- `ostream_params` is a small variadic configuration carrier for `output_file`, allowing open flags and `buffer_size=<n>` style tuning without a dedicated builder type.
- Integration role: this header extends the core formatting library into filesystem/process I/O territory while still leaning on `format.h` types, `format_string`, `format_args`, and buffers. `os.cc` supplies nearly all non-inline behavior.
- ABI/binary relevance: class layouts and enum flag values matter externally; Windows-only declarations (`open_windows_file`, custom `system_category`) create platform-conditional public surface; `FMT_USE_FCNTL` can remove major API chunks at compile time.
- Risks: API availability is conditional and easy to assume incorrectly on restricted platforms; `file` methods are not `noexcept` and destructor semantics differ from explicit `close()`; comments warn that some invalid uses can crash on Windows rather than throwing.
- Study notes: treat this as the API map, not the behavior source. Pair each class with `os.cc` before reasoning about error paths, retries, and buffering.
