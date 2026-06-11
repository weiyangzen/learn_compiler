# Research: sources/systemtap/setupdwfl.cxx

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/setupdwfl.cxx`
- Purpose: DWFL setup/support layer for pass 2/3 symbol and debuginfo resolution, including kernel/user offline module reporting, sysroot-adjusted search paths, module dependency expansion, debuginfo downloads, and build-id extraction.
- Important symbols: `setup_dwfl_kernel()` overloads and `setup_dwfl_user()` create populated `Dwfl*`; `modname_from_path()` normalizes module filenames; `setup_mod_deps()` and `setup_dwfl_report_kernel_p()` prune kernel-module scanning; `internal_find_debuginfo()` intercepts debuginfo lookup and optionally invokes ABRT; `get_kernel_build_id()` and `download_kernel_debuginfo()` handle kernel debuginfo recovery.
- Dependencies/config: libdwfl/libelfutils, optional `debuginfod`, ABRT helper `abrt-action-install-debuginfo-to-abrt-cache`, `System.map`, `modules.dep`, kernel build trees, `/sys/kernel/notes`, env vars `SYSTEMTAP_DEBUGINFO_PATH`, `DEBUGINFOD_PROGRESS`, and session fields like `sysroot`, `download_dbinfo`, `verbose`.
- Integration role: shared infrastructure that makes probe derivation and symbol resolution work against kernels, kernel modules, user binaries, and their debuginfo sources.
- Risks/study notes: relies on global static state (`current_session_for_find_debuginfo`, offline search globals), so it is not thread-safe; ABRT/debuginfo download path mixes UI, timing, subprocess control, and retry state; full-path/user-module heuristics are intentionally approximate; recursive re-entry after kernel debuginfo download can change behavior materially.
