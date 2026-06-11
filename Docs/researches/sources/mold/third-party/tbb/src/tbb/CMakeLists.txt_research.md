# Research: sources/mold/third-party/tbb/src/tbb/CMakeLists.txt

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/CMakeLists.txt`
- Purpose: defines the core `tbb` library target, its sources, compile/link settings, install rules, pkg-config generation, and env-script generation hook.
- Important symbols/configuration: target `tbb` / alias `TBB::tbb`, compile defs like `__TBB_BUILD`, optional `__TBB_USE_ITT_NOTIFY`, `VERSION`/`SOVERSION`, `TBB_LINUX_SEPARATE_DBG`, `TBB_BUILD_APPLE_FRAMEWORKS`, pkg-config name selection.
- Dependencies/integration role: central build node for the runtime; links `Threads::Threads`, emits installable `.pc` files, and invokes `tbb_gen_vars` when available.
- Risks/study notes: many platform/packaging branches live here; ABI names, debug-symbol splitting, Windows legacy import-lib copies, and install path templating are all controlled from this file.
