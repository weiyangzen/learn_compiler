# Research: sources/mold/third-party/tbb/integration/windows/oneapi/vars.bat

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/integration/windows/oneapi/vars.bat`
- Purpose: oneAPI-specific Windows bridge that derives TBB locations from the oneAPI environment.
- Important symbols/configuration: requires `SETVARS_CALL` and `ONEAPI_ROOT`; seeds `TBB_TARGET_ARCH` from `INTEL_TARGET_ARCH`; optional `all` maps to `vc_mt`.
- Dependencies/integration role: sets `TBBROOT` and, if present, `TBB_DLL_PATH`; intended to run under `setvars.bat`.
- Risks/study notes: unlike the generic env script, it does not export `PATH`/`LIB`/`INCLUDE`; it is a partial helper, not a full standalone environment configurator.
