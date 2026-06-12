# Research: sources/llvm-project/openmp/runtime/src/kmp_i18n.cpp

## Purpose
Implements the OpenMP runtime internationalization and user-facing diagnostic pipeline. It lazily opens a platform message catalog, falls back to the compiled default catalog, formats localized messages, appends hints and system errors, and routes output through the runtime I/O layer before fatal errors abort the process.

## Important APIs/Data Structures
- `__kmp_i18n_catopen`, `__kmp_i18n_catclose`, and `__kmp_i18n_catgets` manage catalog lifetime and lookup.
- `__kmp_msg_format`, `__kmp_msg_error_code`, `__kmp_msg_error_mesg`, `__kmp_msg`, and `__kmp_fatal` implement the high-level message API declared in `kmp_i18n.h`.
- `kmp_i18n_cat_status_t` tracks `KMP_I18N_CLOSED`, `KMP_I18N_OPENED`, and `KMP_I18N_ABSENT`; the volatile `status` controls lazy open and fallback behavior.
- Unix builds use `nl_catd cat`, `catopen`, `catgets`, and `catclose`; Windows builds use `HMODULE cat`, `LoadLibraryEx`, `FormatMessageW`, a cached `kmp_i18n_table_t`, and `KMP_CODEPAGE`.
- `get_section(id)` and `get_number(id)` split packed message IDs into default-catalog table coordinates.

## Control Flow
First lookup enters `__kmp_i18n_catgets`. If `status` is closed, `__kmp_i18n_catopen` takes a bootstrap lock and calls the platform `__kmp_i18n_do_catopen` once. Unix skips external catalog loading for English `LANG`, otherwise opens `libomp.cat` or `libguide.cat`, validates the catalog version, and emits warnings if requested. Windows similarly skips English thread locales, constructs a locale-specific resource DLL path next to the runtime DLL, loads it as a data file, validates the version, and caches converted messages.

Message formatting starts with a catalog ID and variadic arguments. Unix delegates parameter-numbered formatting to the runtime string buffer printf helpers. Windows uses `FormatMessage` syntax and strips carriage returns. `__kmp_msg` chooses an `Info`, `Warning`, or `Fatal` wrapper format, consumes additional variadic `kmp_msg_t` hints or system errors until `__kmp_msg_null`, frees allocated strings, and prints through `__kmp_printf`. `__kmp_fatal` prints through the same path and then aborts.

## Dependencies
- Includes runtime infrastructure from `kmp.h`, `kmp_debug.h`, `kmp_io.h`, `kmp_lock.h`, `kmp_os.h`, `kmp_environment.h`, `kmp_i18n_default.inc`, and `kmp_str.h`.
- Uses generated message IDs from `kmp_i18n.h` and compiled default tables from `kmp_i18n_default.inc`.
- Depends on platform facilities: POSIX message catalogs and `strerror_r` on Unix-like systems; Win32 locale, DLL, code page, and `FormatMessage` APIs on Windows.

## Integration Points
- Diagnostic macros throughout the runtime call into this implementation through `KMP_INFORM`, `KMP_WARNING`, `KMP_FATAL`, `KMP_SYSFAIL`, and related helpers.
- Catalog-open warnings recursively use the same message path but set `status` to absent first, forcing safe default-message fallback.
- Output integrates with `kmp_io.cpp` via `__kmp_printf`, and synchronization uses bootstrap locks from the lock runtime.
- Consistency checks and cleanup code in other runtime files rely on these routines for fatal lock, environment, ITT, allocation, and system-call diagnostics.

## Risks
- Lazy catalog opening is shared global state; incorrect status transitions or missing bootstrap locking would create races or repeated opens.
- Windows message caching owns allocated strings until `catclose`; leaks or use-after-free are possible if table state and catalog state diverge.
- Locale and code-page behavior is platform-dependent, and malformed `LANG`, `NLSPATH`, `KMP_CODEPAGE`, or resource DLL layouts can change warning behavior.
- The warning-off path still must free all preallocated variadic messages; adding new message types without updating cleanup would leak memory.

## Test/Build Signals
- Build signals include successful compilation on both Unix and Windows branches and presence of generated `kmp_i18n_id.inc` and `kmp_i18n_default.inc`.
- Runtime signals include default-message fallback for English or missing catalogs, version-mismatch warnings only when warnings are enabled, correct formatted hints/system errors, and process abort after `KMP_FATAL`.
- Platform-specific tests should cover `strerror_r` variants, Windows `FormatMessage` conversion, and catalog close/reopen during runtime shutdown.
