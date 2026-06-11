# Research: sources/mold/third-party/tbb/integration/cmake/generate_vars.cmake

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/integration/cmake/generate_vars.cmake`
CMake helper for generating environment setup scripts from templates. Important configuration inputs are `SOURCE_DIR`, `BINARY_DIR`, `BIN_PATH`, `TBB_INSTALL_VARS`, `TBB_CMAKE_INSTALL_LIBDIR`, `VARS_TEMPLATE`, and `VARS_NAME`; it uses `configure_file` and platform-specific path substitutions such as `TBBROOT_REPLACEMENT`, `LIBRARY_PATH_REPLACEMENT`, `BINARY_PATH_REPLACEMENT`, and `CMAKE_ENVIRONMENT_SOURCING_STRING`. Integration role: emits runtime/install-time vars scripts for oneTBB packaging. Risks/study notes: output is only generated if missing in the non-install case, so stale generated files can persist; the comment has a typo (“Reuired”), but logic is clear.
