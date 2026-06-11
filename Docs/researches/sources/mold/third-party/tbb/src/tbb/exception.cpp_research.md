# Research: sources/mold/third-party/tbb/src/tbb/exception.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/exception.cpp`
- Purpose: central exception throwing and error-to-exception conversion logic for the runtime.
- Important symbols: `throw_exception`, `handle_perror`, `bad_last_alloc::what`, `user_abort::what`, `missing_wait::what`, `terminate_on_exception`, GCC rethrow workaround helpers.
- Dependencies: `_exception.h`, `_assert.h`, `_template_helpers.h`, standard exceptions, and optionally `<cxxabi.h>` for the GCC bug workaround.
- Integration role: maps internal `exception_id` values to concrete exceptions and supports no-exception builds by printing and aborting.
- Configuration: `TBB_USE_EXCEPTIONS` switches between real throws and aborts; `__TBB_STD_RETHROW_EXCEPTION_POSSIBLY_BROKEN` enables runtime detection/fix for old libstdc++ behavior.
- Risks: `handle_perror` truncates messages to 255 bytes; the GCC workaround touches ABI internals (`__cxa_get_globals`), so it is tightly coupled to specific libstdc++ versions.
