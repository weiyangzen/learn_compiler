# Research: sources/mold/third-party/tbb/test/common/doctest.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/mold/third-party/tbb/test/common/doctest.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/mold/third-party/tbb/test/common/doctest.h/chunk-69e001276cbd-00001-of-00002_research.md` |
| 2 | 262144-323849 | `Docs/researches/chunks/sources/mold/third-party/tbb/test/common/doctest.h/chunk-69e001276cbd-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-69e001276cbd-00001-of-00002`

## `sources/mold/third-party/tbb/test/common/doctest.h`

This chunk is the first half of an auto-generated single-header copy of doctest 2.4.11, modified by Intel for oneTBB tests. It provides both the public doctest API and, when `DOCTEST_CONFIG_IMPLEMENT` is defined, much of the implementation. It is test infrastructure, not mold linker logic.

Important configuration is macro-driven. The header detects compiler/version/platform via `DOCTEST_MSVC`, `DOCTEST_CLANG`, `DOCTEST_GCC`, `DOCTEST_ICC`, `DOCTEST_PLATFORM_*`, and toggles behavior for exceptions, POSIX signals, Windows SEH, multithreading, DLL export/import, colored output, and disabled tests. `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` implies `DOCTEST_CONFIG_IMPLEMENT`; `DOCTEST_CONFIG_DISABLE` turns registration/assertion macros into mostly empty or evaluation-only forms. ABI-facing knobs include `DOCTEST_INTERFACE`, `DOCTEST_SYMBOL_EXPORT`, `DOCTEST_SYMBOL_IMPORT`, `DOCTEST_INTERFACE_DECL`, and `DOCTEST_INTERFACE_DEF`.

Core public symbols include `doctest::String`, `Contains`, `Approx`, `IsNaN`, `Context`, `IReporter`, `IContextScope`, `TestCaseData`, `AssertData`, `MessageData`, `ContextOptions`, and result/stat structs such as `TestRunStats` and `CurrentTestCaseStats`. `String` is a custom small-string implementation with a 24-byte inline buffer and heap fallback; many doctest internals use it to avoid depending heavily on `std::string` in the forward-facing API.

The macro surface is extensive: `TEST_CASE`, `SUBCASE`, `TEST_SUITE`, `CHECK`, `REQUIRE`, `WARN`, binary comparison variants, exception assertions, BDD aliases, reporter/listener registration, exception translator registration, and message/context helpers. Registration works through static initialization helpers such as `DOCTEST_REGISTER_FUNCTION`, `regTest`, and `setTestSuite`, using anonymous names generated with `__COUNTER__` or `__LINE__`.

The implementation portion visible here defines string storage, assertion decomposition, context scope logging, exception translation, subcase traversal, test registration, timing, crash/signal handling, reporter registration, XML writing, XML reporter behavior, and the beginning of a JUnit reporter. Runtime state is centralized in `detail::ContextState`, with global pointer `g_cs`; test counters may use `MultiLaneAtomic` unless disabled. There is a TBB-specific MSVC workaround in `doctest_thread_local_wrapper` to avoid constructing/destructing unused thread-local objects during process/runtime teardown.

Dependencies are mostly standard C/C++ headers: streams, containers, atomics, mutexes, strings, time, math, signals, filesystem-ish POSIX calls, and platform APIs. Windows paths include `windows.h`, SEH, console colors, CRT report handling, and debugger detection. POSIX paths include `unistd.h`, `sys/time.h`, `sigaction`, `sigaltstack`, and `/proc/self/status` for debugger detection on Linux. XML writer code is copied from Catch2.

Integration role: this header is the testing framework used by TBB tests inside the vendored mold tree. Test translation units include it and use macros to register tests at static initialization time. A single translation unit likely defines `DOCTEST_CONFIG_IMPLEMENT` or `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` to emit the implementation.

Risks and sharp edges:
- Static initialization is central to test registration; ordering and duplicate test names can matter.
- `String::substr` computes `size() - 1 - pos`, so callers must avoid invalid `pos`.
- Global `g_cs` must be initialized by `Context` before assertions outside normal test execution; otherwise paths using `getContextOptions()`/reporters can be fragile.
- Signal/SEH handlers alter process-global handlers during test execution.
- XML output performs escaping and UTF-8 validation but only checks encoding form, not all XML scalar validity.
- Macro-heavy assertion decomposition can produce surprising compile errors for complex expressions, especially with overloaded operators.

Study notes: treat this file as vendored/generated infrastructure. Prefer changing test code or doctest configuration macros rather than editing this header. When debugging tests, follow the path from `TEST_CASE` registration to `detail::getRegisteredTests()`, then `Context::run()` in the implementation portion. For assertion behavior, focus on `ResultBuilder`, `ExpressionDecomposer`, `AssertData`, and the `DOCTEST_ASSERT_*` macros.

### Chunk 2: `chunk-69e001276cbd-00002-of-00002`

## `sources/mold/third-party/tbb/test/common/doctest.h`

Partial view of doctest’s implementation section, focused on reporters, command-line parsing, and test execution.

**Purpose:** Implements doctest runtime behavior: console/JUnit reporting, option parsing, context lifecycle, test discovery filtering, ordering, execution, query modes, and default `main()` when `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` is enabled.

**Important symbols/configuration:**
- `JUnitReporter`: emits JUnit XML via `XmlWriter`; records testcase timing, failures, errors, subcase names, and optional doctest version/timestamps.
- `ConsoleReporter`: default human-readable reporter; prints intro/help, registered reporters, test summaries, failures, messages, contexts, subcase stack, durations, and failure reason diagnostics.
- `DebugOutputWindowReporter`: Windows-only reporter forwarding console output to the debugger output window when a debugger is active.
- `DOCTEST_REGISTER_REPORTER("junit", 0, JUnitReporter)` and `"console"` register built-in reporters.
- `parseOptionImpl`, `parseOption`, `parseFlag`, `parseCommaSepArgs`, `parseIntOption`: command-line parsing helpers.
- `Context::parseArgs`: maps CLI filters/options into `ContextState`, including test filters, reporter selection, ordering, random seed, range execution, abort threshold, color/output flags, query flags, and timing/version controls.
- `Context::run`: central execution engine.
- `IReporter` interface helpers expose active/stringified `INFO()` contexts to reporters.
- Config macros affect behavior: `DOCTEST_PLATFORM_WINDOWS`, `DOCTEST_CONFIG_NO_UNPREFIXED_OPTIONS`, `DOCTEST_CONFIG_OPTIONS_PREFIX`, `DOCTEST_CONFIG_NO_EXCEPTIONS`, `DOCTEST_CONFIG_NO_INCLUDE_IOSTREAM`, `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN`, `DOCTEST_CONFIG_DISABLE`.

**Dependencies:** Uses C++ standard library streams, strings, vectors, sets, sorting, formatting, file streams, randomization via `std::rand`, and platform-specific Windows debug output hooks. It depends heavily on doctest internals visible by symbol only here: `ContextState`, `TestCase`, `TestCaseData`, `AssertData`, `MessageData`, `SubcaseSignature`, `FatalConditionHandler`, reporter registries, filter matching, comparators, timers, color handling, and exception translation.

**Integration role:** This file is a bundled single-header doctest implementation used by the TBB test subtree. It supplies both the test framework runtime and optional generated `main()`, so test binaries including it with implementation macros get command-line test selection, execution, and reporting without a separate library. Reporter registration lets test runs choose `console`, `junit`, listeners, or Windows debug output through CLI filters.

**Risks/notes:**
- `parseIntOption` explicitly notes a TODO: it uses `std::atoi`, relying on weak/ambiguous failed-parse behavior.
- Reporter objects are manually allocated and deleted in `Context::run`; cleanup is centralized in `cleanup_and_return`.
- If no requested reporter matches, there is only a TODO comment; behavior may be silent or incomplete depending on surrounding code.
- `rand` ordering uses `std::srand`/`std::rand`, so randomness is simple and global-state based.
- Output path handling opens `p->out` directly with `std::fstream::out`; failure handling is not visible in this chunk.
- Global state such as `g_cs`, `g_no_colors`, and `is_running_in_test` makes execution contextful and relevant for nested or concurrent use.
- Mutex locks protect reporter logging paths, but broader global framework state is still shared.
- Query modes reuse reporters through `report_query`; `count`, `list-test-cases`, `list-test-suites`, help/version/reporters all exit early.
- Subcases are executed by repeated test invocation until `nextSubcaseStack` is empty; reporters receive `test_case_reenter` between passes.

**Study notes:** Start from `Context::run` to understand runtime flow: set global context, configure output, choose reporters, handle query mode, collect/sort tests, apply filters/ranges, execute each selected test with subcase traversal, finalize stats, notify reporters, clean up. Then study `ConsoleReporter` for the visible user-facing semantics and `JUnitReporter` for CI/XML integration behavior.
