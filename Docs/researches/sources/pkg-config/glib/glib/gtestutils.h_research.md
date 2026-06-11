# Research: sources/pkg-config/glib/glib/gtestutils.h

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gtestutils.h`
Purpose: public test-framework API and macro surface for assertions, test registration, subprocess trapping, seeded randomness, log decoding, and test data file lookup.

Important symbols/configuration:
- Assertion macros: `g_assert_cmpstr/int/uint/hex/float`, `g_assert_no_error`, `g_assert_error`, `g_assert_true/false/null`, `g_assert`, `g_assert_not_reached`.
- Test-mode query macros are thin views over `g_test_config_vars`: `g_test_initialized()`, `g_test_quick()`, `g_test_perf()`, `g_test_undefined()`, etc.
- Registration helpers: `g_test_add()`, `g_test_add_func()`, `g_test_add_data_func()`, `g_test_add_data_func_full()`.
- Trap APIs and flags: deprecated `GTestTrapFlags`, current `GTestSubprocessFlags`, and `g_test_trap_assert_*` macros.
- Internal/public ABI structures: `GTestConfig`, `GTestLogType`, `GTestLogMsg`, `GTestLogBuffer`, `GTestFileType`.

Dependencies/integration:
- Depends on GLib message/error/string/list headers.
- Most macros delegate to implementation functions in `gtestutils.c`; `g_test_add()` does typed fixture adaptation via a casted `g_test_add_vtable()` call.

Risks:
- The assertion macros expand to aborting/reporting helpers; callers must understand that most failures terminate unless nonfatal support is enabled elsewhere.
- `g_test_add()` relies on function-pointer casting for typed fixtures; that is intentional for C ergonomics but not type-safe at the ABI level beyond matching conventions.
- Public macros expose `g_test_config_vars` layout indirectly, so the `GTestConfig` fields are part of the practical API contract.

Study notes:
- This header mixes end-user API with semi-internal and explicitly “internal ABI” entry points used by tools like `gtester`.
- `GMutex`/`GCond`-style zero-init conventions are mirrored here in `G_ONCE_INIT`/`G_PRIVATE_INIT` patterns elsewhere in GLib.
