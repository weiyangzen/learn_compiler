# Research: sources/pkg-config/main.c

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/main.c`
- Purpose: main CLI entrypoint for `pkg-config`; parses options, sets global behavior, resolves packages, and prints versions/variables/dependencies/flags.
- Important symbols: global option state such as `pkg_flags`, `want_exists`, `want_list`, `want_static_lib_list`, `want_validate`; callbacks `define_variable_cb()` and `output_opt_cb()`; `process_package_args()`; `options_table[]`; Windows-specific `init_pc_path()`.
- Dependencies: internal modules `pkg.h` and `parse.h`; GLib option parsing/types; environment variables such as `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `PKG_CONFIG_SYSROOT_DIR`, `PKG_CONFIG_TOP_BUILD_DIR`, `PKG_CONFIG_DISABLE_UNINSTALLED`, `PKG_CONFIG_LOG`, `PKG_CONFIG_DEBUG_SPEW`.
- Integration role: orchestrates all repository `pkg-config` core behavior by configuring search dirs, global variables, dependency mode (`Requires`/`Requires.private`/static libs), and final output.
- Risks/study notes: output-mode compatibility is enforced centrally and some incompatible flags are silently downgraded to warnings; `want_static_lib_list` defaults from compile-time `ENABLE_INDIRECT_DEPS`; many behaviors are controlled through mutable globals in `pkg.c`/`parse.c`.
