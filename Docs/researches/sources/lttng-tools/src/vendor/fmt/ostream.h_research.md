# Research: sources/lttng-tools/src/vendor/fmt/ostream.h

Source group: `group-007342-8318c2ad0190`
Grouped report: `Docs/researches/groups/group-007342-8318c2ad0190_research.md`

## `sources/lttng-tools/src/vendor/fmt/ostream.h`
- Adds `std::ostream`/`std::wostream` interoperability on top of core `{fmt}` formatting, including `ostream_formatter`, `streamed(...)`, and `print`/`println` overloads for C++ streams.
- Important symbols: `detail::write_ostream_unicode`, `detail::write_buffer`, `detail::format_value`, `detail::streamed_view`, `basic_ostream_formatter`, `ostream_formatter`, `streamed`, `vprint`, `print`, and `println`.
- Windows-specific code probes concrete streambuf implementations to recover an underlying `FILE*` and, if it is a TTY, routes UTF-8 output through `write_console`. MSVC uses a friend-injection trick via `file_access` and `std::filebuf::_Myfile`; libstdc++ on Windows uses `__gnu_cxx::stdio_*filebuf`.
- `basic_ostream_formatter` formats arbitrary stream-insertable types by streaming them into a temporary `basic_memory_buffer` via `formatbuf`, then reusing the normal string formatter. This makes ostream formatting a compatibility layer rather than a fast path.
- Integration role: depends on `chrono.h` for `formatbuf`, on `format.h` for buffers/format contexts, and on OS console helpers for Unicode correctness on Windows terminals.
- ABI/binary relevance: explicit template instantiation hack for `file_access` reaches into implementation-private `std::filebuf` internals, which is inherently library-version-sensitive; RTTI availability (`FMT_USE_RTTI`) changes the Unicode console path.
- Risks: stream formatting inherits `operator<<` semantics, locale state, and exceptions; private-member access and dynamic_cast-based probing are non-portable by design; direct Unicode console writing only applies in narrow Windows cases, so behavior differs across standard libraries and terminals.
- Study notes: there are two distinct use cases here: `fmt::streamed(x)` for arbitrary streamable types inside format strings, and `fmt::print(os, ...)` for printing formatted output to existing streams. The latter still formats into a `{fmt}` buffer first, then writes.
