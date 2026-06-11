# Research: sources/mold/third-party/tbb/src/tbb/tools_api/disable_warnings.h

Source group: `group-007408-cecba3983e36`
Grouped report: `Docs/researches/groups/group-007408-cecba3983e36_research.md`

## `sources/mold/third-party/tbb/src/tbb/tools_api/disable_warnings.h`
- Purpose: central pragma shim that suppresses known compiler warnings while building the ITT tools API sources.
- Important configuration: gated by `ITT_PLATFORM==ITT_PLATFORM_WIN`, `_MSC_VER`, and `__INTEL_COMPILER`; disables a small fixed set of MSVC warnings (`593`, `344`, `174`, `4127`, `4306`) and Intel compiler warnings (`869`, `1418`, `1419`).
- Dependencies: only `ittnotify_config.h` for platform/compiler macros.
- Integration role: intended to be included around ITT API code that intentionally uses constructs triggering noisy but accepted diagnostics.
- Risks and study notes: warning suppression is broad and numeric, so compiler-version drift can hide real issues or make the file less portable; no push/pop scoping appears here, so include placement matters.
