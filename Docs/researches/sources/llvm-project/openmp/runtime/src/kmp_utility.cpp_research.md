# Research: sources/llvm-project/openmp/runtime/src/kmp_utility.cpp

## Purpose

`kmp_utility.cpp` provides small runtime utility routines. On x86 and x86_64 it queries CPUID information into `kmp_cpuinfo_t`, including signature, family/model/stepping, APIC ID, SSE2, RTM, hybrid-core flag, brand string, and parsed frequency. On all platforms it expands host names and runtime-generated file-name patterns. When OMPT support is not compiled, it also defines no-op OMPT tool symbols expected by the version script.

## Important APIs/Data Structures

- `__kmp_query_cpuid(kmp_cpuinfo_t *p)` fills CPU information on x86/x86_64 builds.
- `__kmp_parse_frequency(const char *frequency)` is a file-local helper that parses a floating-point value followed by `MHz`, `GHz`, or `THz` and returns hertz as `kmp_uint64`.
- `kmp_cpuinfo_t` receives `initialized`, `signature`, `family`, `model`, `stepping`, `apic_id`, feature flags, `name`, and `frequency` fields.
- `kmp_cpuid` and `kmp_cpuid_t` are the raw CPUID register containers used by `__kmp_x86_cpuid`.
- `__kmp_expand_host_name(char *buffer, size_t size)` writes the host name or `"unknown"`.
- `__kmp_expand_file_name(char *result, size_t rlen, char *pattern)` expands `%H`/`%h` for host, `%P`/`%p` for default team thread count, `%I`/`%i` for process ID, optional numeric width, and `%%`.
- `ompt_start_tool` and `ompt_libomp_connect` are stub symbols under `!OMPT_SUPPORT`.

## Control Flow

CPUID querying starts by marking the output initialized and assuming SSE2 by default. It calls CPUID leaf 0 to get the maximum supported basic leaf, then leaf 1 to fill CPU signature fields and feature flags. If hyper-threading/APIC information is present, it records the initial APIC ID from EBX. If leaf 7 is available, it records RTM and hybrid-core flags. It then reads the three extended brand-string leaves beginning at `0x80000002`, null-terminates the brand string, and parses the substring after the final space as a frequency with a unit suffix.

Host-name expansion is platform-specific. Windows calls `GetComputerNameA`, WASI always returns `"unknown"`, and other platforms call `gethostname` with a sentinel byte near the end of the buffer to detect truncation. Failures and truncation are replaced with `"unknown"`.

File-name expansion first computes the default decimal width for `__kmp_xproc`. It then copies literal pattern characters until the output buffer is full or the pattern ends. On `%`, it parses an optional width, dispatches known specifiers, writes formatted replacements through safe string/printf wrappers, and leaves unknown specifiers as a literal `%` followed by normal processing of the following character. If the pattern still has unprocessed characters after the result buffer fills, it raises `KMP_FATAL(FileNameTooLong)`.

The OMPT fallback block defines externally visible C symbols that return or assign null so link/version-script expectations are satisfied in non-OMPT builds.

## Dependencies

- Includes `kmp.h` for `kmp_cpuinfo_t`, CPUID structures, global runtime values such as `__kmp_xproc` and `__kmp_dflt_team_nth`, tracing/debug/fatal macros, platform macros, and integer format macros.
- Includes `kmp_i18n.h` for `KMP_FATAL(FileNameTooLong)`.
- Includes `kmp_str.h` for safe string and snprintf wrappers.
- Includes `kmp_wrapper_getpid.h` for portable `getpid`.
- Includes `<float.h>` for `DBL_MAX`.
- Uses platform APIs: `__kmp_x86_cpuid` on x86/x86_64, `GetComputerNameA` on Windows, and `gethostname` on non-Windows/non-WASI platforms.

## Integration Points

Runtime initialization can call `__kmp_query_cpuid` before debug settings are fully initialized, so comments note that tracing may be limited in early calls. The populated CPU feature fields feed runtime feature decisions elsewhere through `kmp_cpuinfo_t`.

Runtime settings that accept file-name patterns use `__kmp_expand_file_name` to produce per-host, per-process, or per-thread-count paths for output files such as profiles, traces, or diagnostics.

The host-name helper is only exposed through file-name expansion in this file, but it can be used by other runtime utilities through its external definition.

Non-OMPT builds depend on the stub `ompt_start_tool` and `ompt_libomp_connect` symbols so exported-symbol scripts and consumers can link consistently even without tool support.

## Risks

CPU brand-string frequency parsing is heuristic. It only parses the substring after the last space and only recognizes exact `MHz`, `GHz`, and `THz` suffixes, so modern brand strings without frequency or with different formatting produce zero frequency.

`__kmp_query_cpuid` reads extended brand leaves without checking the maximum extended CPUID leaf in this file. On expected x86 targets this is conventional, but it remains an assumption.

`__kmp_expand_file_name` treats output truncation as fatal only after detecting remaining input. Widths above 1024 are reset to one, and malformed or unknown percent sequences are preserved in a partial literal form. Tests need to pin down these compatibility semantics before changing parser behavior.

`__kmp_expand_host_name` requires `size >= sizeof("unknown")`; callers must provide a large enough buffer. The non-Windows truncation check uses `buffer[size - 2]`, so very small buffers would be invalid without the debug assertion.

The MinGW process-ID formatting path uses `%lld` for selected 64-bit architectures, while other paths use `%d`; portability depends on `pid_t` representation and wrapper macros staying consistent.

## Test/Build Signals

Build coverage should include x86/x86_64 and non-x86 targets, Windows, WASI, MinGW, and OMPT-enabled versus non-OMPT configurations.

CPU tests can validate that `__kmp_query_cpuid` sets `initialized`, preserves a null-terminated brand string, and fills feature flags without crashing. Unit-level tests for `__kmp_parse_frequency` would cover valid MHz/GHz/THz strings, null input, bad units, zero/negative values, and overflow-like values, though the helper is file-local.

File-name expansion tests should cover literal patterns, `%H`, `%P`, `%I`, `%%`, lowercase variants, numeric widths, unknown percent sequences, null pattern, exact-fit buffers, and too-long patterns raising `FileNameTooLong`.

Host-name tests should cover success, failure, and truncation paths where platform mocking is available. Non-OMPT build verification should confirm the fallback OMPT symbols are exported and return null/no-op behavior.
